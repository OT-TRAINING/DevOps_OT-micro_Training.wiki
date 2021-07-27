Problem Statement 7 || day 7

> * For the reference of [AWS IAM.](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
> * For the reference of [AWS Lambda.](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
> * For the reference of [AWS Config.](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

## Must Do :

- Create  Amazon S3 bucket ACLs and policies. 
- Enable AWS Config to monitor for compliance violations of S3.
- Send a notification event though SNS  for any violations.
- Create an IAM Role that grants a Lambda function permissions to read/update S3 bucket policies.
- Create a Lambda function that corrects the ACLs and policies and send the notification.
- The remedial Lambda function should be triggered  via AWS Config 