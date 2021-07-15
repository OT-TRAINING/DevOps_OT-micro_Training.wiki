In this LAB we will be working on deploying OT0Microservic Application using Kubernetes.

Must-Do:
  - Setup elasticsearch database as statefulset and make sure persistent volume is attached to it.
  - Setup and deploy salary application inside Kubernetes using Deployment manifest.
  - Externalize the property file in salary application using the concept of ConfigMap.
  - Try to deploy the second version of code for salary application using RollingDeployment strategy.
    
Good to Do:
  - Setup and deploy frontend application as well inside Kubernetes cluster.
  - Create an ingress rule for the frontend application and try to access it.