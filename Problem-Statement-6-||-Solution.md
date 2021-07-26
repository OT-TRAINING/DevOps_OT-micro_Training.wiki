# Solution || Day 6

As we have already made modules to setup network architecture and ec2 instance. We will be using the ec2 module to setup salary instance.

## Step 1: Setup salary instance using terraform

## Step 2: Create a Cloudwatch alarm for CPU with threshold of >60%

2.1: Go to AWS **Cloudwatch > Alarms > All alarms > Create alarm**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.1.png" width="750"></kbd>
</div>
</br>

2.2: Select metrics > AWS Namespaces > EC2 > Per-Instance Metrics

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.2.png" width="750"></kbd>
</div>
</br>

2.3: Filter using instance id and select the metrics you want to monitor.

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.3.png" width="750"></kbd>
</div>
</br>

2.4: Configure cloudwatch alarm

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.4.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.4.2.png" width="750"></kbd>
</div>
</br>

2.5: Configure SNS email notification

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.5.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.5.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.5.3.png" width="750"></kbd>
</div>
</br>

2.6: Go to mail and subscribe to the SNS notification

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.6.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.6.2.png" width="750"></kbd>
</div>
</br>

2.7: Validate if the cloudwatch alarm sends an sns notification when alarm turns "in alarm" and when it turns "OK"

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.7.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.7.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step2.7.3.png" width="750"></kbd>
</div>
</br>

## Step 3: Setup another instance using terraform

## Step 4: Setup X-Ray integrated application

## Step 5: Custom metrics to monitor memory utilization

5.1: Setup cloudwatch metrics agent

```bash
sudo yum install amazon-cloudwatch-agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s
```

5.2: Validate metrics on cloudwatch, go to **Cloudwatch > Metrics > All metrics > CWAgent > "ImageId, InstanceId, InstanceType"**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step5.2.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step5.2.2.png" width="750"></kbd>
</div>
</br>

5.3: Follow  **Step 2** to setup an alarm to check if the memory utilization reaches above 75%.

## Step 6: Aggregate the logs generated in EC2 linux machine syslog file on Cloudwatch logs

6.1: Setup Cloudwatch log agent

```bash
sudo yum update -y
sudo yum install -y awslogs
```

6.2: Update /etc/awslogs/awslogs.conf, by adding following line under the "[general]" section.

```bash
file = /var/log/message # Or any other log file path that you want to be monitored by cloudwatch
```

6.3: Start cloudwatch log agent service

```bash
sudo systemctl start awslogsd
sudo systemctl enable awslogsd.service
```

6.4: Validate monitored logs on cloudwatch, go to **Cloudwatch > Log groups > /var/log/messages**

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step6.4.1.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step6.4.2.png" width="750"></kbd>
</div>
</br>

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day6step6.4.3.png" width="750"></kbd>
</div>
</br>
