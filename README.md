# AWS High-Availability Infrastructure

Individual AWS lab documenting a public load balancer and private EC2 web servers across two Availability Zones in Ohio (`us-east-2`). The repository contains console and terminal evidence from the build.

## Architecture

```mermaid
flowchart TB
    Client["Internet client"] --> IGW["Internet gateway"]
    subgraph VPC["VPC · 10.0.0.0/16"]
        IGW
        IGW --> ALB["Public ALB · HTTP 80"]
        ALB --> TG["Target group · HTTP 80"]
        TG --> A["Private EC2 · us-east-2a"]
        TG --> B["Private EC2 · us-east-2b"]
        ASG["Auto Scaling group and launch template"] -. manages .-> A
        ASG -. manages .-> B
    end
```

| Availability Zone | Public subnet | Private subnet |
| --- | --- | --- |
| `us-east-2a` | `10.0.1.0/24` | `10.0.3.0/24` |
| `us-east-2b` | `10.0.2.0/24` | `10.0.4.0/24` |

## Deployment and security

1. Create the VPC, allocate the four subnets and attach an internet gateway. Configure public subnet routes through the gateway for the internet-facing ALB.
2. Place the ALB in both public subnets. Configure the HTTP listener to forward to the EC2 target group and use HTTP health checks.
3. Configure the launch template for private instances without public IPv4 addresses. Place the Auto Scaling group across the private subnets and attach it to the target group.
4. Allow the target HTTP port from the ALB security group to the private instance security group. Keep administrative access separate from the public web path. Validate health checks and the application response.

The recorded ALB listener uses HTTP on port 80. The evidence does not establish an HTTPS listener, TLS termination, public uptime, an interruption test, or load-test results. The route-table and outbound provisioning details are deployment instructions where the screenshots do not show the full settings.

## Implementation evidence

| Evidence | Recorded observation |
| --- | --- |
| [VPC](vpc.png), [subnets](subnet.png), [internet gateway](igw.png) | Custom VPC, two public/private subnet pairs and attached gateway |
| [ALB](load%20balance%202.png), [target group](tg2.png) | Internet-facing ALB and a target-group snapshot with four registered targets |
| [Launch template](lt.png), [Auto Scaling](asg.png) | Launch template and an ASG snapshot with desired capacity of two and two healthy instances |
| [Instance inventory](ec2%201.png), [ALB rules](alb.png), [private instance rules](alb2.png) | Private compute placement and security-group configuration |
| [Terminal response](aws1.png) | Successful `curl http://localhost` from a private web server |

The target-group and Auto Scaling screenshots document separate snapshots. The implementation evidence is historical. This case study has no running AWS endpoint and requires no AWS account to review.

## My contribution

I configured and documented the VPC, subnet layout, gateway, security groups, ALB, target group, launch template and Auto Scaling group. The [GitHub repository](https://github.com/Naser-devops/aws-high-availability-infrastructure) contains the lab evidence.
