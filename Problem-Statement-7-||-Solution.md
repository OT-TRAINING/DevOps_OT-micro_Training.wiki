# Solution || Day 7

## Step 1 : Setup Required IAM Roles and policies

1.1: Create role for AWS config, Go to **AWS IAM > Roles > Create role**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step1.1.png" width="750"></kbd>
</div>
</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step1.2.png" width="750"></kbd>
</div>
</br>

1.2: Create role for config service

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step1.3.png" width="750"></kbd>
</div>
</br>

1.3: Go to AWS config service role and attach policies

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step1.4.png" width="750"></kbd>
</div>
</br>

1.4: Create policy for s3 bucket

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketTagging",
                "s3:GetObjectRetention",
                "s3:PutIntelligentTieringConfiguration",
                "s3:GetObjectVersionTagging",
                "s3:PutMetricsConfiguration",
                "s3:CreateBucket",
                "s3:ListBucket",
                "s3:GetBucketAcl",
                "s3:ReplicateObject",
                "s3:PutObject",
                "s3:GetObjectAcl",
                "s3:GetObject",
                "s3:PutBucketLogging",
                "s3:PutLifecycleConfiguration",
                "s3:GetObjectVersionAcl",
                "s3:GetBucketOwnershipControls",
                "s3:DeleteObject",
                "s3:DeleteBucket",
                "s3:PutBucketVersioning",
                "s3:GetObjectVersion"
            ],
            "Resource": [
                "arn:aws:s3:::ot-test-config-check-bucket-26072021",
                "arn:aws:s3:::ot-test-config-check-bucket-26072021/*"
            ]
        },
        {
            "Sid": "VisualEditor1",
            "Effect": "Allow",
            "Action": "s3:ListAllMyBuckets",
            "Resource": "*"
        }
    ]
}
```

1.5: Create policy and go back to attch permission to role tab and refresh.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step1.5.png" width="750"></kbd>
</div>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step1.6.png" width="750"></kbd>
</div>
</br>

## Step 2 : Setup AWS Cloud config

2.1: Go to **AWS config service > Get started**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step2.1.png" width="750"></kbd>
</div>
</br>

2.2: Configure AWS config

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step2.2.1.png" width="750"></kbd>
</div>
</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step2.2.2.png" width="750"></kbd>
</div>
</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step2.2.3.png" width="750"></kbd>
</div>
</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step2.2.4.png" width="750"></kbd>
</div>
</br>

## Step 3 : Create IAM Role for AWS Lambda Service

3.1: Go to **AWS IAM > Roles > Create role**

3.2: Create role for Lambda service

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step3.2.png" width="750"></kbd>
</div>
</br>

3.3: Create policy for lambda

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "SNSPublish",
            "Effect": "Allow",
            "Action": [
                "sns:Publish"
            ],
            "Resource": "*"
        },
        {
            "Sid": "S3GetBucketACLandPolicy",
            "Effect": "Allow",
            "Action": [
                "s3:GetBucketAcl",
                "s3:GetBucketPolicy"
            ],
            "Resource": "*"
        },
        {
            "Sid": "S3PutBucketACLAccess",
            "Effect": "Allow",
            "Action": "s3:PutBucketAcl",
            "Resource": "arn:aws:s3:::*"
        },
        {
            "Sid": "LambdaBasicExecutionAccess",
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "*"
        }
    ]
}
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step3.3.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step3.3.2.png" width="750"></kbd>
</div>
</br>

3.4: Go back to create role tab attach the recently made policy and create the role.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step3.4.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step3.4.2.png" width="750"></kbd>
</div>
</br>

## Step 4 : Create Cloudwatch event rule

4.1: Go to **AWS Cloudwatch > Events > Rules > Create Rule**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step4.1.png" width="750"></kbd>
</div>
</br>

4.2: Create the custom event rule by editing the config rule pattern.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step4.2.png" width="750"></kbd>
</div>
</br>

```json
{
  "source": [
    "aws.config"
  ],
  "detail": {
    "requestParameters": {
      "evaluations": {
        "complianceType": [
          "NON_COMPLIANT"
        ]
      }
    },
    "additionalEventData": {
      "managedRuleIdentifier": [
        "S3_BUCKET_PUBLIC_READ_PROHIBITED",
        "S3_BUCKET_PUBLIC_WRITE_PROHIBITED"
      ]
    }
  }
}
```

4.3: Setup sns topic

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step4.3.1.png" width="750"></kbd>
</div>
</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step4.3.2.png" width="750"></kbd>
</div>
</br>

## Step 5 : Create Lambda function

5.1: Go to **AWS Lambda > Create function** and configure Lambda

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.1.png" width="750"></kbd>
</div>
</br>

5.2: Add trigger and search for Eventbridge(Cloudwatch Events)

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.2.png" width="750"></kbd>
</div>
</br>

5.3: Go to code source and add python script

```python
import boto3
from botocore.exceptions import ClientError
import json
import os

ACL_RD_WARNING = "The S3 bucket ACL allows public read access."
PLCY_RD_WARNING = "The S3 bucket policy allows public read access."
ACL_WRT_WARNING = "The S3 bucket ACL allows public write access."
PLCY_WRT_WARNING = "The S3 bucket policy allows public write access."
RD_COMBO_WARNING = ACL_RD_WARNING + PLCY_RD_WARNING
WRT_COMBO_WARNING = ACL_WRT_WARNING + PLCY_WRT_WARNING

def policyNotifier(bucketName, s3client):
    try:
        bucketPolicy = s3client.get_bucket_policy(Bucket = bucketName)
        sns = boto3.client('sns')
        subject = "Potential compliance violation in " + bucketName + " bucket policy"
        message = "Potential bucket policy compliance violation. Please review: " + json.dumps(bucketPolicy['Policy'])
        response = sns.publish(
            TopicArn = os.environ['TOPIC_ARN'],
            Subject = subject,
            Message = message
        )
    except ClientError as e:
        print("No bucket policy found; no alert sent.")

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    resource = list(event['detail']['requestParameters']['evaluations'])[0]
    bucketName = resource['complianceResourceId']
    complianceFailure = event['detail']['requestParameters']['evaluations'][0]['annotation']
    if(complianceFailure == ACL_RD_WARNING or complianceFailure == PLCY_RD_WARNING):
        s3.put_bucket_acl(Bucket = bucketName, ACL = 'private')
    elif(complianceFailure == PLCY_RD_WARNING or complianceFailure == PLCY_WRT_WARNING):
        policyNotifier(bucketName, s3)
    elif(complianceFailure == RD_COMBO_WARNING or complianceFailure == WRT_COMBO_WARNING):
        s3.put_bucket_acl(Bucket = bucketName, ACL = 'private')
        policyNotifier(bucketName, s3)
    return 0  
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.3.png" width="750"></kbd>
</div>
</br>

5.4: Go to **Lambda Configuration > Enironment variables** and add environment variable TOPIC_ARN as the SNS topic ARN

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.4.1.png" width="750"></kbd>
</div>
</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.4.2.png" width="750"></kbd>
</div>
</br>

5.5: Go to **Lambda Configuration > Permissions** and update the existing role as the one we created for AWS Lambda service.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.5.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step5.5.2.png" width="750"></kbd>
</div>
</br>

## Step 6 : Validate architecture

6.1: Go to AWS s3

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step6.1.png" width="750"></kbd>
</div>
</br>

6.2: Give full read and list permissions to the bucket.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step6.2.png" width="750"></kbd>
</div>
</br>

6.2: Go to AWS Config and check the dashboard or go to the particular rule to check the compliance status of resource.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step6.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day7step6.2.png" width="750"></kbd>
</div>
</br>