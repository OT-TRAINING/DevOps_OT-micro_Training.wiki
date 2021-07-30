# Solution || Day 10

## Step 1 : Initialization Setup

1.1: Install Kubectl in your VM

```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl  /usr/local/bin/
```

1.2: Create .kube directory and .kube/config file in your home directory

```bash
mkdir ~/.kube
touch ~/.kube/config
```

- ~/.kube/config

```yml
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkekNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdGMyVnkKZG1WeUxXTmhRREUyTWpjMU56ZzRNVGt3SGhjTk1qRXdOekk1TVRjeE16TTVXaGNOTXpFd056STNNVGN4TXpNNQpXakFqTVNFd0h3WURWUVFEREJock0zTXRjMlZ5ZG1WeUxXTmhRREUyTWpjMU56ZzRNVGt3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFTb2paa1NrTWxyQ0lVQ3lQYzR3ZitndUY0N2QwNzkzcE1CMmZzTUNMWDQKTlFhd1JmUGkzeXBUZFEwSWVQMUxBc3dJcGJCZm1RMWdQclNiRk9sdjV2RGJvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVWRFNkpMMVZoa3ZhN1FLdzZyMjRwCllEZlVPd0l3Q2dZSUtvWkl6ajBFQXdJRFNBQXdSUUloQU10NnVYeWRmYkJVTWFFdE51UmZuWE1qTVZySVZRanUKTGx5MFIrZllzN2kzQWlBWGJFU1pOaU5MallJWEx3bWJOZ1VrQmF6ZHJORFRTZTVjY2lOVHJYNVl2UT09Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
    server: https://212.2.241.147:6443
  name: globallogic
contexts:
- context:
    cluster: globallogic
    namespace: sandy
    user: globallogic
  name: globallogic
current-context: globallogic
kind: Config
preferences: {}
users:
- name: globallogic
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJrVENDQVRlZ0F3SUJBZ0lJRnYrNzg1bXhLMzh3Q2dZSUtvWkl6ajBFQXdJd0l6RWhNQjhHQTFVRUF3d1kKYXpOekxXTnNhV1Z1ZEMxallVQXhOakkzTlRjNE9ERTVNQjRYRFRJeE1EY3lPVEUzTVRNek9Wb1hEVEl5TURjeQpPVEUzTVRNek9Wb3dNREVYTUJVR0ExVUVDaE1PYzNsemRHVnRPbTFoYzNSbGNuTXhGVEFUQmdOVkJBTVRESE41CmMzUmxiVHBoWkcxcGJqQlpNQk1HQnlxR1NNNDlBZ0VHQ0NxR1NNNDlBd0VIQTBJQUJQMjNOUGlmMktVd1NWSjEKKzVyM1JNbk5ESTk3NjJDemw2WDJvdEFEeWhzMG5pK2NpWmZPVklCS2dLVXJuWnpxSW9JRXo0NVJJM2ppSWRVUgptcjhIeGFhalNEQkdNQTRHQTFVZER3RUIvd1FFQXdJRm9EQVRCZ05WSFNVRUREQUtCZ2dyQmdFRkJRY0RBakFmCkJnTlZIU01FR0RBV2dCU1U1cmFjVmpRNDVINE1jQjlzTVh6YTZDeWpoREFLQmdncWhrak9QUVFEQWdOSUFEQkYKQWlCRnpkR3Z0akVxdi9FeFhnNTdnWWpYRXpVVU5vdnE5ck1oOWtIdGkyV3RtZ0loQU1pOGowalVVeE5TVmRLSgpWRDJyRm54SlZlaFdpNmxVM2VQdlpUZ1ZnTTBYCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0KLS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkekNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdFkyeHAKWlc1MExXTmhRREUyTWpjMU56ZzRNVGt3SGhjTk1qRXdOekk1TVRjeE16TTVXaGNOTXpFd056STNNVGN4TXpNNQpXakFqTVNFd0h3WURWUVFEREJock0zTXRZMnhwWlc1MExXTmhRREUyTWpjMU56ZzRNVGt3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFUaWlwYWF5cnloTlgvWXkxQmhIV2t2KzJrOGxmZ1U5QnlKVDJob3Z2RmQKM2wzeGNQQ1dBL3A1YUNMRm1IaDZUdzlNMW5aNlM5aWl1K0xLSDFpOHl5TmdvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVWxPYTJuRlkwT09SK0RIQWZiREY4CjJ1Z3NvNFF3Q2dZSUtvWkl6ajBFQXdJRFNBQXdSUUloQUxlT1pRSGFaYldRTys2ZmJpZEMweUw0Z1lKTWpPNjMKd1l0ZkRyTkhvb1NWQWlCUElVelVHa3EvM1BJT2ZMQkhrbzlGMzJCb1I4SHJNNlFDMWFzbkNVanVQQT09Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
    client-key-data: LS0tLS1CRUdJTiBFQyBQUklWQVRFIEtFWS0tLS0tCk1IY0NBUUVFSUFkTk5MVkh1c0Vma0N5dUFXZ1VVSjJFL3lHMlc3ZGFvVWlXcmVqSXVBa3JvQW9HQ0NxR1NNNDkKQXdFSG9VUURRZ0FFL2JjMCtKL1lwVEJKVW5YN212ZEV5YzBNajN2cllMT1hwZmFpMEFQS0d6U2VMNXlKbDg1VQpnRXFBcFN1ZG5Pb2lnZ1RQamxFamVPSWgxUkdhdndmRnBnPT0KLS0tLS1FTkQgRUMgUFJJVkFURSBLRVktLS0tLQo=
```

1.3: Validate Cluster

```bash
kubectl cluster-info
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step1.3.png" width="750"></kbd>
</div>
</br>

## Step 2: Setup a pod for Spring3Hibernate

2.1: Create s3h-pod.yml

```yml
apiVersion: v1
kind: Pod
metadata:
  name: s3h
spec:
  containers:
  - name: s3h
    image: nishantprakashsaini/spring3hibernate:v1
  restartPolicy: Always
```

2.2: Execute manifest file

```bash
kubectl apply -f s3h-pod.yml
```

2.3:  Validate Pod setup

```bash
kubectl get pods s3h 
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step2.3.1.png" width="750"></kbd>
</div>
</br>
```bash
kubectl describe pods s3h
```
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step2.3.2.png" width="750"></kbd>
</div>
</br>

2.4: Cleanup

```bash
kubectl delete -f s3h-pod.yml
```

## Step 3: Setup a replicaset for Spring3Hibernate

3.1: Create s3h-replicaset.yml

```yml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: s3h
  labels:
    app: s3h
spec:
  replicas: 1
  selector:
    matchLabels:
      app: s3h
  template:
    metadata:
      labels:
        app: s3h
    spec:
      containers:
      - name: s3h
        image: nishantprakashsaini/spring3hibernate:v1
        ports:
        - containerPort: 8080
```

3.2: Execute manifest file

```bash
kubectl apply -f s3h-replicaset.yml
```

3.3:  Validate Replicaset setup

```bash
kubectl get replicaset s3h 
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step3.3.1.png" width="750"></kbd>
</div>

```bash
kubectl describe replicaset s3h 
```

</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step3.3.2.png" width="750"></kbd>
</div>
</br>

2.4: Cleanup 

```bash
kubectl delete -f s3h-replicaset.yml
```

## Step 4: Setup a deployment for Spring3Hibernate

4.1: Create s3h-deployment.yml

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: s3h
  labels:
    app: s3h
    env: dev
spec:
  selector:
    matchLabels:
      app: s3h
      env: dev
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: s3h
        env: dev
    spec:
      containers:
      - image: nishantprakashsaini/spring3hibernate:v1
        name: s3h
        ports:
        - containerPort: 8080
```

4.2: Execute manifest file

```bash
kubectl apply -f s3h-deployment.yml
```

4.3:  Validate Pod setup

```bash
kubectl get deployment s3h 
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step4.3.1.png" width="750"></kbd>
</div>

```bash
kubectl describe deployment s3h 
```

</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step4.3.2.png" width="750"></kbd>
</div>
</br>

## Step 5: Setup a service(Load-balancer) for Spring3Hibernate

5.1: Create s3h-service.yml

```yml
apiVersion: v1
kind: Service
metadata:
  name: s3h
spec:
  type: LoadBalancer
  ports:
  - protocol: TCP
    port: 8080
  selector:
    app: s3h
```

5.2: Execute manifest file

```bash
kubectl apply -f s3h-service.yml
```

5.3:  Validate Deployment setup

```bash
kubectl get svc s3h 
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step5.3.1.png" width="750"></kbd>
</div>

```bash
kubectl describe svc s3h 
```

</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step5.3.2.png" width="750"></kbd>
</div>
</br>

## Step 6: Setup a service(Load-balancer) for Spring3Hibernate

6.1: Create mysql.yml

```yml
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  type: ClusterIP
  ports:
  - protocol: TCP
    port: 3306
  selector:
    app: mysql
    env: dev
---
apiVersion: apps/v1 # for versions before 1.9.0 use apps/v1beta2
kind: Deployment
metadata:
  name: mysql
spec:
  selector:
    matchLabels:
      app: mysql
      env: dev
  template:
    metadata:
      labels:
        app: mysql
        env: dev
    spec:
      containers:
      - image: mysql:5.7
        name: mysql
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        - name: MYSQL_PASSWORD
          value: password
        - name: MYSQL_USER
          value: password
        - name: MYSQL_DATABASE
          value: employeedb
        ports:
        - containerPort: 3306
```

6.2: Execute manifest file

```bash
kubectl apply -f mysql.yml
```

6.3:  Validate Mysql setup

```bash
kubectl get svc mysql 
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step6.3.1.png" width="750"></kbd>
</div>

```bash
kubectl describe svc mysql 
```

</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step6.3.2.png" width="750"></kbd>
</div>
</br>

```bash
kubectl get deployment mysql 
```

<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step6.3.3.png" width="750"></kbd>
</div>

```bash
kubectl describe deployment mysql 
```

</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step6.3.4.png" width="750"></kbd>
</div>
</br>

## Step 7 : Validation

</br>
<div align="center">
  <kbd><img src="https://github.com/OT-TRAINING/DevOps_OT-micro_Training/blob/main/day10step7.1.png" width="750"></kbd>
</div>
</br>
