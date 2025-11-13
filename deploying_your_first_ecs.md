# Lab 1: Deploying a "Hello World" Docker Application on Amazon ECS

## 🧭 Objective

In this lab, you will containerize a simple Python "Hello World" application, push it to Amazon Elastic Container Registry (ECR), and deploy it on Amazon Elastic Container Service (ECS) using AWS Fargate.

## ⚙️ Prerequisites

Ensure the following are set up before starting:

- **AWS CLI** installed and configured with permissions for:
  - `AmazonEC2ContainerRegistryFullAccess`
  - `AmazonECSFullAccess`
  - `CloudWatchLogsFullAccess`
- **Docker** installed and running on your system
- An active **AWS Account** with a default VPC (subnets + security groups)
- **IAM role** `ECSExecutionRole` with the `AmazonECSTaskExecutionRolePolicy` attached

## 🪄 Step 1: Create the "Hello World" Docker Application

### 1️⃣ Create a project directory
```bash
mkdir hello-world-docker
cd hello-world-docker
```

### 2️⃣ Create a Dockerfile in the project directory
```dockerfile
# Use the official Python image from the Docker Hub
FROM python:3.9-slim

# Set the working directory
WORKDIR /app

# Copy the hello.py file into the container
COPY hello.py /app/hello.py

# Run the Python application
CMD ["python", "hello.py"]
```

### 3️⃣ Create the Python application file
```python
print("Hello, World from Amazon ECS!")
```

### 4️⃣ Build and verify the Docker image
```bash
docker build -t hello-world-app .
docker images
```

You should see the `hello-world-app` image listed.

## 🐳 Step 2: Push the Docker Image to Amazon ECR

### 1️⃣ Set environment variables
```bash
export AWS_REGION="ap-southeast-1"
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export ECR_REPO="hello-world-app-$(whoami)"
```

### 2️⃣ Create an ECR repository
```bash
aws ecr create-repository --repository-name $ECR_REPO
```

### 3️⃣ Authenticate Docker with ECR
```bash
aws ecr get-login-password --region $AWS_REGION \
| docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
```

**Expected output:**
```
Login Succeeded
```

### 4️⃣ Tag and push your image
```bash
docker tag hello-world-app:latest $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:latest
docker push $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:latest
```

## ☁️ Step 3: Create an ECS Cluster

### 1️⃣ Define and create the ECS cluster
```bash
export ECS_CLUSTER="ecs-cluster-$(whoami)"
aws ecs create-cluster --cluster-name $ECS_CLUSTER
```

## 📦 Step 4: Create an ECS Task Definition

### 1️⃣ Create the task definition file
```bash
cat <<EOF > task-definition.json
{
  "family": "hello-world-task-$(whoami)",
  "networkMode": "awsvpc",
  "executionRoleArn": "arn:aws:iam::$AWS_ACCOUNT_ID:role/ECSExecutionRole",
  "containerDefinitions": [
    {
      "name": "hello-world-container",
      "image": "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/$ECR_REPO:latest",
      "cpu": 256,
      "memory": 512,
      "essential": true,
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-create-group": "true",
          "awslogs-group": "ecs-hello-world",
          "awslogs-region": "$AWS_REGION",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ],
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512"
}
EOF
```

### 2️⃣ Register the task definition
```bash
aws ecs register-task-definition --cli-input-json file://task-definition.json
```

## 🚀 Step 5: Run the ECS Task

### 1️⃣ Get networking values (subnet and security group)
```bash
export SUBNET_ID=$(aws ec2 describe-subnets --query 'Subnets[0].SubnetId' --output text)
export SECURITY_GROUP_ID=$(aws ec2 describe-security-groups --query 'SecurityGroups[0].GroupId' --output text)
```

### 2️⃣ Run the ECS task using Fargate
```bash
aws ecs run-task \
  --cluster $ECS_CLUSTER \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_ID],securityGroups=[$SECURITY_GROUP_ID],assignPublicIp=ENABLED}" \
  --task-definition hello-world-task-$(whoami)
```

### 3️⃣ Verify the task status

1. Open the **Amazon ECS Console**
2. Navigate to **Clusters** → `$ECS_CLUSTER` → **Tasks**
3. Check that the task status is **Running** or **Stopped**

### 4️⃣ View logs in CloudWatch

1. Go to **CloudWatch Logs** → `ecs-hello-world` and confirm the output:
   ```
   Hello, World from Amazon ECS!
   ```

## 🧹 Step 6: Cleanup (Best Practice)

To avoid incurring charges, delete your resources when done:

```bash
aws ecs delete-cluster --cluster $ECS_CLUSTER
aws ecr delete-repository --repository-name $ECR_REPO --force
aws logs delete-log-group --log-group-name ecs-hello-world
```

## 🎉 Conclusion

You have successfully:

- ✅ Built and containerized a Python application
- ✅ Pushed the image to Amazon ECR
- ✅ Deployed the container on Amazon ECS using Fargate
- ✅ Verified the output via CloudWatch Logs

## 💡 Best Practice Notes

- Parameterize region, account ID, and cluster names to avoid hardcoding
- Use `ECSExecutionRole` with least-privilege IAM permissions
- Store task definitions and Dockerfiles in version control
- Regularly clean up old ECR repositories and clusters to minimize cost
- Use CloudWatch Logs for centralized container logging
