starting

1. Install AWS CLI ( "brew install awscli" ) and then configure it to use your AWS access credentials [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html).
2. Create cluster using eksctl [here](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html).
`eksctl create cluster --name tctsy-chat --version 1.17 --without-nodegroup`
3. Create node group using eksctl [here](https://docs.aws.amazon.com/eks/latest/userguide/launch-workers.html).
`eksctl create nodegroup --cluster tctsy-chat --version auto --name standard-nodes --node-type t3.small --node-ami auto --nodes 3 --nodes-min 1 --nodes-max 4`
4. Give other users permissions to control the cluster via [these instructions](https://docs.aws.amazon.com/eks/latest/userguide/add-user-role.html).
- `aws eks --region region-code update-kubeconfig --name cluster_name` can we used to set kubeconfig for the cluster for the new user that is added.
5. Create a certificate -- mine done through [this link](https://docs.rocket.chat/installation/paas-deployments/aws).
6. Create secret and associate with certs via `kubectl create secret tls rc-tls --cert=fullchain.pem --key=privkey.pem`
7. Now provision cluster with the right version of rocket.chat via `helm install tctsy stable/rocketchat -f values.yaml --wait --timeout 600s`
- subsequently, `helm upgrade tctsy stable/rocketchat -f values.yaml --wait --timeout 600s --reuse-values --recreate-pods`
8. Create s3 bucket that can be reached from the cluster via `aws s3api create-bucket --bucket tctsy-dumps --region us-east-2 --create-bucket-configuration LocationConstraint=us-east-2`
- Find the role of the eks cluster in IAM/Roles and attach AmazonS3FullAccess policy to it as per https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html.

Do we need to deploy this?
https://docs.traefik.io/getting-started/install-traefik/#use-the-helm-chart

`helm repo add stable https://kubernetes-charts.storage.googleapis.com`

`helm install tctsy stable/rocketchat -f values.yaml --wait --timeout 600s`

`helm repo add traefik https://containous.github.io/traefik-helm-chart`

`helm install traefik traefik/traefik -f traefik_install.yaml --wait --timeout 600s`

`helm apply -f traefik_ingress'

# manage backups
`kubectl create job --from=cronjob/<name of cronjob> <name of job>`

`kubectl create job --from=cronjob/skbn-mongo-backup my-test-transfer-backup-job`

`kubectl create job --from=cronjob/mongodb-backup my-test-backup-job`