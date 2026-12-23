# Terraform AWS EKS Infrastructure

Infrastructure as Code (IaC) project built with **Terraform** to provision the networking foundation for an AWS environment designed to support Kubernetes workloads.

The project focuses on AWS networking components, including VPC, public and private subnets, Internet Gateway, and route table configuration.

The infrastructure is organized around an AWS Virtual Private Cloud (VPC), with network segmentation between public and private subnets.

### Main components

- **VPC:** Isolated virtual network in AWS.
- **Public Subnets:** Configured with automatic public IP assignment.
- **Private Subnets:** Separate network segments for internal resources.
- **Internet Gateway:** Provides internet connectivity for public subnet routing.
- **Route Tables:** Define traffic routing for the public network.
- **Terraform Variables and Locals:** Centralize project configuration and resource tags.
- **Remote Backend:** S3-based Terraform state configuration.

## Technologies

| Technology | Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS | Cloud provider |
| Amazon VPC | Network isolation |
| Amazon S3 | Remote Terraform state |
| HCL | Infrastructure configuration language |

## Configuration

Before running the project, make sure you have:

- Terraform installed.
- An AWS account.
- AWS credentials configured locally.
- Access to the S3 bucket configured as the Terraform backend.

The project uses the AWS region `us-east-1`.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/emacedolm/terraform-eks-infrastructure.git
cd terraform-eks-infrastructure
```

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Review the execution plan:

```bash
terraform plan
```

Apply the infrastructure:

```bash
terraform apply
```

**Note:** Review the execution plan before applying changes. AWS resources may generate costs.

## Project Goals

This project was developed to practice and demonstrate:

- Infrastructure as Code principles.
- AWS networking fundamentals.
- Terraform resource management.
- Public and private network segmentation.
- Remote state management.
- Cloud infrastructure organization.

## Author

**Esther Lopes Macedo**

Infrastructure | Cloud | Cybersecurity

[GitHub Profile](https://github.com/emacedolm)
