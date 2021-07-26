Problem Statement 7 || day 7

> * For the reference of [AWS IAM.](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
> * For the reference of [AWS Lambda.](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
> * For the reference of [AWS Config.](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

## Must Do :

- Enable AWS Config to monitor Amazon S3 bucket ACLs and policies for compliance violations.
- Create an IAM Role and Policy that grants a Lambda function permissions to read S3 bucket policies and send alerts through SNS.
- Create and configure a CloudWatch Events rule that triggers the Lambda function when AWS Config detects an S3 bucket ACL or policy violation.
- Create a Lambda function that uses the IAM role to review S3 bucket ACLs and policies, correct the ACLs, and notify your team of out-of-compliance policies.
- Verify the monitoring solution.