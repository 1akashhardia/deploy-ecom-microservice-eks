# Deploy a ecom microservice app on EKS

## Microservice ecom app
Ecom app consists of these 4 services:
- account api service
- inventory api service
- shopping api service
- UI 


UI service calls these apis to display content.
2 different UI options are there on 2 different paths. SSR using asp.net on root / path & react on /home/react path.


All services should be kept behind an alb.

## Prerequisites
- aws cli
- kubectl
- aws iam authenticator
- eksctl


## Steps
1. build all service's docker images, push them to docker hub. Make sure to update image references in deployments n services.
2. Use eksctl to create the eks cluster/nodes.
    - it uses cloudformation stacks.
    - creates vpc, subnets, rt, igw, sg, iam policy, worker nodes, instance profiles, etc 

3. kubectl to deploy all the applications under /deployment
    - this deploys containers to our worker nodes

4. Make the applications accesible. Create kubernetes services under /service
    - creates clusterIP services and ELBs
    - This makes all the services publicly available. UI and apis.

5. UI should be accesible now. both ssr & react. 
    - create route53 records for react to work as network calls may fail from UI.

6. Can optionally update the albs to use https by giving it a acm cert & updating sgs.
