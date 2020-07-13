-Launch an EC2 Instance
  What is the significance of LTS ubuntu server versus regular one in this case?

-Allocate an Elastic IP
  Click on "Allocate Elastic IP Addresses" not "Allocate New Address"

-Configure DNS
  mostly skip (at least record set CNAME) if your domain name isn't registered

-Get an SSL certificate from Let's Encrypt
Error: WARNING: UNPROTECTED KEY FILE!
fixed by running sudo chmod 600 /path/to/my/key.pem (in Desktop, just name of file)

Error: dpkg was interrupted, you must manually run 'sudo dpkg --configure -a'
Running this is very slow

Connection to 3.128.178.14 port 22: Broken pipe
changed wifi to personal hotspot instead of xfinitywifi

had to establish domain name to obtain certificate - bought godaddy julianrocks.pem and changed nameservers to AWS

