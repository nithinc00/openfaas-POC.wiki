## Welcome to the openfaas-POC wiki!

For the windows setup please follow the below steps
(Use git Bash to run all the commands)

# Step 1
#Install Arkade
command: curl -sSL https://get.arkade.dev/ | sh

# step 2 
# install openfaas using arkade
command : arkade install openfaas
`
Release "openfaas" does not exist. Installing it now.
NAME: openfaas
LAST DEPLOYED: Sun Mar 19 11:22:34 2023
NAMESPACE: openfaas
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
To verify that openfaas has started, run:

  kubectl -n openfaas get deployments -l "release=openfaas, app=openfaas"

To retrieve the admin password, run:

  echo $(kubectl -n openfaas get secret basic-auth -o jsonpath="{.data.basic-auth-password}" | base64 --decode)
=======================================================================
= OpenFaaS has been installed.                                        =
=======================================================================

# Get the faas-cli
curl -SLsf https://cli.openfaas.com | sudo sh

# Forward the gateway to your machine
kubectl rollout status -n openfaas deploy/gateway
kubectl port-forward -n openfaas svc/gateway 8080:8080 &

# If basic auth is enabled, you can now log into your gateway:
PASSWORD=$(kubectl get secret -n openfaas basic-auth -o jsonpath="{.data.basic-auth-password}" | base64 --decode; echo)
echo -n $PASSWORD | faas-cli login --username admin --password-stdin

faas-cli store deploy figlet
faas-cli list

# For Raspberry Pi
faas-cli store list \
 --platform armhf

faas-cli store deploy figlet \
 --platform armhf

# Find out more at:
# https://github.com/openfaas/faas

≡ƒÉ│ arkade needs your support: https://github.com/sponsors/alexellis
`

Step 3:
* Verify openfaas installation
command: kubectl -n openfaas get deployments -l "release=openfaas, app=openfaas"
![image](https://user-images.githubusercontent.com/65301458/226156562-cd39f49e-b777-435b-9526-fbe5b0f061ad.png)

Step 4:
To retrieve the admin password, run:
command: echo $(kubectl -n openfaas get secret basic-auth -o jsonpath="{.data.basic-auth-password}" | base64 --decode)

step 5:
Get the faas-cli
command: curl -SLsf https://cli.openfaas.com | sh
![image](https://user-images.githubusercontent.com/65301458/226156918-6d0c8a10-8cb7-45cc-a0a9-0900069dad07.png)


# step 6 : Forward the gateway to your machine
kubectl rollout status -n openfaas deploy/gateway
kubectl port-forward -n openfaas svc/gateway 8080:8080 &

# Step 7:
# List of OpenFaas tepmplates in the store
faas-cli template store list
 
# Step 8:
#Create a new function with lang type Java11
faas-cli new openfaasjavapoc-fn --lang java11
