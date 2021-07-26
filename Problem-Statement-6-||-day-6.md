## Labs detail || Cloudwtach and X-Ray

It is been  said that the setup is half done if it's not been monitored. 

Amazon CloudWatch is a monitoring and observability service which provides you with data and actionable insights to monitor your applications, respond to system-wide performance changes, optimize resource utilization, and get a unified view of operational health. 

You can use CloudWatch to detect anomalous behavior in your environments, set alarms, visualize logs and metrics side by side, take automated actions, troubleshoot issues, and discover insights to keep your applications running smoothly.

On the other hand, AWS X-Ray helps developers analyze and debug production, distributed applications, such as those built using a microservices architecture. With X-Ray, you can understand how your application and its underlying services are performing to identify and troubleshoot the root cause of performance issues and errors.

In this lab we will try to explore 
- monitoring of AWS Resources with Pre-defined and Custom metrics on Cloudwatch. 
- centralised logging and analysis of log events
- alerting when any anomaly is detected
- application monitoring insights and tracing

> * For the reference of [Cloudwatch.](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
> * For the reference of [AWS X-Ray.](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html)

Application - https://github.com/aws-samples/aws-xray-sdk-node-sample

## Must Do

- Create EC2 Instance using Terraform for salary application.

- Create a Cloudwatch alarm for CPU with threshold of >60%.

- Configure alarm to send a SNS notification to you through an email.

- Create another EC2 Instance using Terraform.

- Setup LAMP application including XRAY integration and validate using X-ray Traces and Service Map.

## Good to do:

- Create custom metrics to monitor memory utilization of EC2 and setup an alarm if crosses 75%.

- Aggregate the logs generated in EC2 linux machine syslog file on Cloudwatch logs.
