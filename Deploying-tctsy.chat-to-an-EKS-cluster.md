## Starting

1. Install AWS CLI ( "brew install awscli" ) and then configure it to use your AWS access credentials [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html).
2. Create cluster using eksctl [here](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html).
`eksctl create cluster --name tctsy-chat --version 1.17 --without-nodegroup`
3. Create node group using eksctl [here](https://docs.aws.amazon.com/eks/latest/userguide/launch-workers.html).
`eksctl create nodegroup --cluster tctsy-chat --version auto --name standard-nodes --node-type t3.small --node-ami auto --nodes 3 --nodes-min 1 --nodes-max 4`
4. Give other users permissions to control the cluster via [these instructions](https://docs.aws.amazon.com/eks/latest/userguide/add-user-role.html).
- `aws eks --region region-code update-kubeconfig --name cluster_name` can we used to set kubeconfig for the cluster for the new user that is added.
5. Register your domain name (for testing we used "flostest.online") using AWS Route 53 -- this will automatically create a "hosted zone" in Route 53.
6. Create a certificate -- mine done through [this link](https://docs.rocket.chat/installation/paas-deployments/aws). For dev, you can also just use open ssl with `openssl req -newkey rsa:2048 -nodes -keyout key.pem -x509 -days 365 -out fullchain.pem`.
7. Create a secret and associate with certs via `kubectl create secret tls rc-tls --cert=fullchain.pem --key=privkey.pem`
8. Update this values.yaml file to use your host name and secret name and any passwords you want.
9. Now provision cluster with the right version of rocket.chat via `helm install tctsy stable/rocketchat -f values.yaml --wait --timeout 600s`
- subsequently, `helm upgrade tctsy stable/rocketchat -f values.yaml --wait --timeout 600s --reuse-values --recreate-pods`
10. Create s3 bucket that can be reached from the cluster via `aws s3api create-bucket --bucket tctsy-dumps --region us-east-2 --create-bucket-configuration LocationConstraint=us-east-2`
- Find the role of the eks cluster in IAM/Roles and attach AmazonS3FullAccess policy to it as per https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html.

## Do we need to deploy this?
https://docs.traefik.io/getting-started/install-traefik/#use-the-helm-chart

`helm repo add stable https://kubernetes-charts.storage.googleapis.com`

`helm install tctsy stable/rocketchat -f values.yaml --wait --timeout 600s`

`helm install traefik stable/traefik -f traefik_install.yaml --wait --timeout 600s`

`kubectl apply -f traefik_ingress`

Now run the following, `kubectl describe svc traefik` and copy the "LoadBalancer Ingress", which should be a long domain name. This value will need to be used to create a record in the "hosted zone" of your DNS name. The simple record created in Route 53 will point to Network Load Balancer (NLB) created when traefik was installed above.

## Setup pod/container that will house the mapping to persistent volume for backup jobs and then schedule them to run nightly
```
kubectl apply -f mongo_backup_pvc.yaml 
kubectl apply -f backup_pv_pod.yaml
kubectl apply -f mongo_backup_all_manifests.yaml
```
## if you can't wait, you can run the backup jobs manually as follows
```
kubectl create job --from=cronjob/skbn-mongo-backup my-test-transfer-backup-job
kubectl create job --from=cronjob/mongodb-backup my-test-backup-job
```

## to restore you will need to do the following
```
kubectl apply -f skbn_mongo_restore_job.yaml
kubectl apply -f mongo_restore_job
```
## creating your own docker image and pushing it to dockerhub (need dockerhub login credentials)
```
meteor build --server-only --directory /tmp/rc-build
cp .docker/Dockerfile /tmp/rc-build
cd /tmp/rc-build
docker build --tag tctsychat:7.1 . --no-cache
docker tag tctsychat:7.1 tctsy/tctsy.chat:latest
docker login
docker push tctsy/tctsy.chat:latest
```
## Note: at this point, docker images are created and posted to dockerhub automatically when we create a release in github (via github actions) so the above step can be ignored.

## dev setup to make and test changes
```
git clone https://github.com/tctsy/Rocket.Chat.git
cd Rocket.Chat
meteor npm install
meteor npm start
```
make changes and then push back up to repo and create a release.

## now load this newly updated docker image on to the server -- validate the repository and image in value.yaml beforehand
```
helm upgrade tctsy stable/rocketchat -f values.yaml --wait --timeout 600s --reuse-values
```

## if you need to login to the mongodb console, do the following
```
kubectl exec -it <name of mongoPrimary0 pod> /bin/bash
```

## To renew a cert
```
sudo certbot certonly --manual --email bizzbyster@gmail.com -d tctsy.chat
```

That command will provide the name of a file and the contents of the file that will need to be present at a given location under http://tctsy.chat. In order to put those there, create an S3 bucket by name of "tctsy.chat" and then enable static web pages to be served from that bucket and make it publicly accessible. Now go to your Route 53 A record and make it point to your S3 bucket instead of the NLB load balancer that it does by default. At this point certbot can continue and will validate that we own the domain and renew the cert. Afterwards, repoint tctsy.chat to the network load balancer. This will generate the two .pem files that then need to be uploaded to the EKS cluster. Delete the secret and then re-create it using command above with .pem files in local directory and then

```
helm upgrade --install tctsy stable/rocketchat -f values.yaml --wait --timeout 600s
helm upgrade --install traefik stable/traefik -f traefik_install.yaml --wait --timeout 600s
kubectl apply -f traefik_ingress
```