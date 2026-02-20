# aws-microservices-terraform

Terraform IaC for Enterprise Microservices Platform on AWS.

## Provisions
- VPC (public/private subnets)
- EKS cluster
- ECS Fargate (for 1 service)
- ECR repositories
- IAM roles/policies
- AWS Secrets Manager (baseline)
- ALB (ingress)

## Next
- Add modules: vpc, eks, ecs, ecr, iam, secrets, monitoring
