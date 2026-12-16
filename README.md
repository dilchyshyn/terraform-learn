# AWS VPC + EC2 with Terraform

Terraform configuration for a small AWS network with a web server running nginx.

## Architecture

```mermaid
flowchart TB
    user([Internet]) --> igw[Internet Gateway]
    subgraph vpc["VPC 10.0.0.0/16"]
        igw --> rt["Public route table<br/>0.0.0.0/0 → IGW"]
        subgraph public["Public subnet 10.0.1.0/24"]
            subgraph sg["Security group: inbound TCP 80"]
                ec2["EC2 t3.micro<br/>Amazon Linux 2023 + nginx"]
            end
        end
        subgraph private["Private subnet 10.0.2.0/24"]
            empty["No internet route"]
        end
        rt --> ec2
    end
```

## What it creates

| Resource | Purpose |
|---|---|
| VPC | Isolated network, `10.0.0.0/16` |
| Public subnet | Hosts the web server and assigns it a public IP |
| Private subnet | Has no route to the internet; empty for now |
| Internet gateway | Connects the VPC to the internet |
| Route table and association | Sends the public subnet's outbound traffic to the gateway |
| Security group | Allows inbound HTTP only, and all outbound traffic |
| EC2 instance | Installs and starts nginx on first boot via `user_data` |

The AMI ID is not hardcoded: the latest Amazon Linux 2023 image is looked up in the SSM Parameter Store.

## Usage

Requires [Terraform](https://developer.hashicorp.com/terraform/install) and AWS credentials with permission to manage VPC and EC2 resources. Resources are created in `eu-central-1`.

```bash
terraform init
terraform plan
terraform apply
```

Open the address from the `url` output over `http://`. nginx may take a minute or two to start.

Remove everything when finished, since the resources may be billed:

```bash
terraform destroy
```

## Possible improvements

- Move the region, CIDR blocks and instance type into variables
- Store state remotely in S3
- Spread subnets across several availability zones
- Add HTTPS behind a load balancer
