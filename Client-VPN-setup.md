Steps to setting up the Client VPN with Jenkins.

1. First, we need to generate some certificates and keys.  These also need to be imported into AWS Certificate Manager.  Follow steps 1-9 [here.](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/authentication-authorization.html) 

2.  If you already haven't, deploy the foundation of this stack:   steps 1-4 [here](https://github.com/esn89/jenkins-ha-https#deploying-the-stacks)

3.  Since there won't be any hosted zone names, the command to deploy the Jenkins application should include the server certificate ARN and and the client certificate ARN:

```
sceptre --var "servercertarn=arn:aws:acm:eu-central-1:123412341234:certificate/aa1a1aa1-a1a1-1a11-aaaa-1111111a1a11" \
--var "clientrootcertarn=arn:aws:acm:eu-central-1:123412341234:certificate/111a1a11-1111-1a1a-a1a1-1a111a1111a1" \
delete prod/jenkinsapplication.yaml
```