# Lab submission materials

## 2. ECR repository with the pushed `latest` image and a recent push timestamp

![ECR_Ready](images/solutions/task1_enr_ready.png)

> Q: why is it better to push every release under a new tag (v1, v2) than to overwrite one tag such as latest? Think about which code the next deployment would run, for example one that only changes an environment variable, and how you would go back to the previous version.

A: If I overwrite `latest`, changing just an environment variable can also deploy new code. With separate tags I can keep `v1` or switch back to it after deploying `v2`

## Exercise 2 (3 points)

Definition json:
```json
{
  "taskDefinitionArn": "arn:aws:ecs:us-east-1:583215036409:task-definition/arxiv-search:1",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "583215036409.dkr.ecr.us-east-1.amazonaws.com/arxiv-search:v1",
      "cpu": 0,
      "portMappings": [
        {
          "containerPort": 8000,
          "hostPort": 8000,
          "protocol": "tcp",
          "name": "app-8000-tcp",
          "appProtocol": "http"
        }
      ],
      "essential": true,
      "environment": [
        {
          "name": "INDEX_URI",
          "value": "s3://arxiv-search-index-583215036409/index/index.parquet"
        }
      ],
      "environmentFiles": [],
      "mountPoints": [],
      "volumesFrom": [],
      "ulimits": [],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/arxiv-search",
          "awslogs-create-group": "true",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        },
        "secretOptions": []
      },
      "systemControls": []
    }
  ],
  "family": "arxiv-search",
  "taskRoleArn": "arn:aws:iam::583215036409:role/LabRole",
  "executionRoleArn": "arn:aws:iam::583215036409:role/LabRole",
  "networkMode": "awsvpc",
  "revision": 1,
  "volumes": [],
  "status": "ACTIVE",
  "requiresAttributes": [
    {
      "name": "com.amazonaws.ecs.capability.logging-driver.awslogs"
    },
    {
      "name": "ecs.capability.execution-role-awslogs"
    },
    {
      "name": "com.amazonaws.ecs.capability.ecr-auth"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.19"
    },
    {
      "name": "com.amazonaws.ecs.capability.task-iam-role"
    },
    {
      "name": "ecs.capability.execution-role-ecr-pull"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.18"
    },
    {
      "name": "ecs.capability.task-eni"
    },
    {
      "name": "com.amazonaws.ecs.capability.docker-remote-api.1.29"
    }
  ],
  "placementConstraints": [],
  "compatibilities": [
    "EC2",
    "FARGATE",
    "MANAGED_INSTANCES"
  ],
  "runtimePlatform": {
    "cpuArchitecture": "X86_64",
    "operatingSystemFamily": "LINUX"
  },
  "requiresCompatibilities": [
    "FARGATE"
  ],
  "cpu": "512",
  "memory": "1024",
  "registeredAt": "2026-12-14T15:06:17.035Z",
  "registeredBy": "arn:aws:sts::583215036409:assumed-role/voclabs/user4934022=mmalek@student.agh.edu.pl",
  "enableFaultInjection": false,
  "tags": []
}
```

> Q: which role does ECS use to pull the image, and which one does our code use to download the index? What would happen to a task whose task role cannot read the bucket?

A: ECS uses the execution role to pull the image. The app uses the task role to read the index from S3. Without read access the app fails at startup

## Exercise 3 (3 points)

![VPC_Ready](images/solutions/task3_vpc_ready.png)

> Q: which traffic of our app goes through the NAT Gateway? Someone learns the private IP address of one of your tasks: what are the two things that stop them from sending a request to it?

A: Downloads from ECR, S3 and Hugging Face go through NAT. So do logs sent to CloudWatch. The internet has no route to the private IP and the task security group only allows requests from the load balancer.

## Exercise 4 (3 points)

![EC2_Ready](images/solutions/task4_ec2_ready.png)

### Output of my search through the load balancer
```bash
(mlops-course-agh-lab-09)% export ALB=http://arxiv-search-624496338.us-east-1.elb.amazonaws.com
(mlops-course-agh-lab-09)% curl "$ALB/health"                                            
{"status":"ok"}                                                                                                                                 

(mlops-course-agh-lab-09)% curl "$ALB/search?q=speculative+decoding&k=3"
{"took_ms":47.76,"results":'[{"id":"2610.08678","title":"Secure Speculative Decoding for Large Language Models","url":"https://arxiv.org/abs/2610.08678","published":"2026-10","categories":"cs.CR cs.AI cs.LG","score":0.6472},{"id":"2602.13836","title":"Speculative Decoding with a Speculative Vocabulary","url":"https://arxiv.org/abs/2602.13836","published":"2026-02","categories":"cs.CL","score":0.6292},{"id":"2608.08721","title":"LibraSpec: Dynamic Diffusion-Based Speculative Decoding via Marginal-Gain-Driven Optimization","url":"https://arxiv.org/abs/2608.08721","published":"2026-08","categories":"cs.CL cs.AI","score":0.5821}]'}
     
(mlops-course-agh-lab-09)% curl "$ALB/version"
{"version":"v1","model":"minishlab/blink-8M@593ed556","papers":76661,"index_built_at":"2026-12-14T14:45:14Z"}
```


### startup times compared with the container on your laptop
1. On my laptop
```json
{"event": "startup", "version": "dev", "model_seconds": 0.05, "index_seconds": 0.38, "papers": 76661}
```

2. On AWS
```json
[
    {
        "@timestamp": "2026-12-14 18:31:50.899",
        "@logStream": "ecs/app/4d1d96f487684147b953892dbce0c432",
        "model_seconds": "1.51",
        "index_seconds": "4.22",
        "papers": "76661"
    },
    {
        "@timestamp": "2026-12-14 18:31:08.362",
        "@logStream": "ecs/app/9d4c97b5c3134335861e2c9147e3a9c8",
        "model_seconds": "1.6",
        "index_seconds": "4.37",
        "papers": "76661"
    },
]
```

> Q: what would happen to a task that needs 70 seconds to start if the health check grace period were 0?

A: ECS could replace the task after 3 failed health checks before it finishes starting. The same could happen to each replacement

## Exercise 5

> Q: Before the test, predict: how many tasks would 20 users need to keep the CPU at 50%, and what will the policy do with a maximum of 4?

A: My example search returned `"took_ms": 47.76`, so assuming 50ms per task (10 tasks per s at 50% CPU util), 0.9 tasks per user per second, I think we would need 2 tasks to serve 20 users. The policy will not use up the maximum of 4 tasks in this scenario

![Locust](images/solutions/task5_locust.png)

![AWS_metrics](images/solutions/task5_metrics.png)

![AWS_logs](images/solutions/task5_logs.png)

["CSV CPUUtil"](images/solutions/CPUUtilization__HealthyHostCount__TargetResponseTi-2026_12_14_19_00_00-2026_12_14_19_29_00-UTC.csv)
["CSV logs"](images/solutions/log-analytics-results-2026-12-14.csv)

> Q: How many tasks did the service run with 20 users, and how long did it take from the start of the 20 users to each new healthy task? Compare it with your prediction.

A: I predicted 2 tasks but the service reached the limit of 4. The second task was healthy after about 6 minutes and the other two after about 8 minutes.

> Q: What were the p95 latencies from Locust, from the ALB and from the app with 20 users? Order them and explain the differences.

A: With 20 users I would expect Locust > ALB > app

- Locust p95 reached about 2900 ms early in the test. It includes the round trip to AWS.
- The ALB also includes time waiting for the app
- The app measures the search itself. Its p95 was about 2700 ms at 19:07 UTC and 209 ms at 19:15 UTC.

> Q: Why does scale-in wait much longer than scale-out?

A: Scaling out quickly keeps requests from piling up. Waiting longer to remove tasks avoids adding them back after a short dip in traffic.

## Clenup

```bash
(mlops-course-agh-lab-09)% aws ecs list-clusters --query "clusterArns"
aws elbv2 describe-load-balancers --query "LoadBalancers[].LoadBalancerName"
aws ec2 describe-nat-gateways --filter Name=state,Values=pending,available --query "NatGateways[].NatGatewayId"
aws ec2 describe-addresses --query "Addresses[].PublicIp"
aws ecr describe-repositories --query "repositories[].repositoryName"
aws s3api list-buckets --query "Buckets[?starts_with(Name, 'arxiv-search')].Name"
aws logs describe-log-groups --log-group-name-prefix /ecs/arxiv-search --query "logGroups[].logGroupName"

[]
[]
[]
[]
[]
[]
[]
(mlops-course-agh-lab-09)%
```