# Pacman demo 

I share my pacman demo if you want to test it on your side.

## Overview 

It consist in migrating a Pacman application from Openshift on azure to EKS on AWS

![Migration demo](image.png)

## Challenges that kasten will overcome in this demo

- Not the same cloud provider 
- Not the same kubernetes distribution
- Not the same API (for instance no `route` api on EKS)
- Not the same storage

## Install on openshift 

create the scc pacman (only once per cluster)
```
oc create -f pacman-scc.yaml
```

create the ns `<yourname>-pacman`
```
oc create ns mika-pacman
# default context
oc project mika-pacman
```

create the service account pacman-mongodb and pacman-nodejs
```
oc create sa pacman-mongodb 
oc create sa pacman-nodejs
```

map the scc to the service account pacman-mongodb, because mongodb need to run as 1001
```
oc adm policy add-scc-to-user pacman -z pacman-mongodb
```

The image are public but you may reach your download quota at docker. Create a docker pull secret and link the sa default and pacman-mongodb to this secret 
```
oc create secret docker-registry my-dockerhub-secret \
  --docker-username=<your-username> \
  --docker-password=<your-password> \
  --docker-email=<your-email>
oc secrets link pacman-mongodb my-dockerhub-secret --for=pull
oc secrets link pacman-nodejs my-dockerhub-secret --for=pull  
```

deploy
```
oc create -f pacman.yaml
```

Acces the route and make a score 

# Backing up 

Create a policy for the namespace and just backup + export 

# Import 

Now switch to the EKS cluster and do an import but do not restore just after import.

# restore

Go the last restore point 

- exclude api that comes from openshift : clusterserviceversion, routes ...
- exclude the storage class that comes from azure 
- transform the storage class in the PVC 
- transform the service pacman in a LoadBalancer but not the pacman-mongodb 

Launch the restore and access the pacman service load balancer check the score you created on openshift is on EKS now 

Happy pacman.
