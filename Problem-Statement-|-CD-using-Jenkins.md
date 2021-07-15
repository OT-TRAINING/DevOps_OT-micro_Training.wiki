In this Lab we will be working on creating CD pipelines on jenkins and will be learning about multiple deployment strategy as well.

Must-Do:
   - As we already have incorporated the CI pipeline for Salary application, now we will try to implement CD with the same application.
   - Create a Jenkins pipeline to deploy the next version of the Salary application code on the server.
   - In the previous deployment method you guys have observed that there will be downtime when service is restarting. So now let's try to implement rolling deployment on 2 servers so that if one server is getting updated the other server can still serve the traffic.
   - Now let's assume there is a major code change and we have to plan a deployment for it by making sure that in case of failure, downtime should be minimal and rollback is quick, so to achieve this we will try to deploy the salary application using the (Blue/Green) or (Red/Black) deployment strategy.

Good to Do:
   - Create a similar pipeline in Azure DevOps to deploy the salary application on the servers.
   - Use deployment group inside Azure DevOps for deployment purposes.