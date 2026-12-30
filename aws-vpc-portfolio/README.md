# Secure, Highly Available VPC on AWS

A hands-on build of a two-AZ network for application servers in `ap-south-1` (Mumbai). The servers sit in private subnets, reach the internet through NAT gateways and are administered through a bastion host.

**Status:** in progress. The load balancer and target group are next.

## Architecture

```mermaid
flowchart TB
    Admin([Admin laptop]) -->|SSH 22| IGW[Internet gateway]
    Users([Users]) -.->|planned| IGW
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph PUB["Public subnets (2 AZs)"]
            B[Bastion host]
            ALB["Application Load Balancer (planned)"]
            NAT["NAT gateways, one per AZ"]
        end
        subgraph PRIV["Private subnets (2 AZs), Auto Scaling group"]
            S["EC2 app servers, port 8000"]
        end
    end
    IGW --> B -->|SSH 22| S
    IGW -.-> ALB -.->|8000| S
    S -->|outbound only| NAT --> IGW
```

## Network layout

| Availability Zone | Public subnet | Private subnet |
|---|---|---|
| ap-south-1a | 10.0.0.0/20 | 10.0.128.0/20 |
| ap-south-1b | 10.0.16.0/20 | 10.0.144.0/20 |

## Design decisions

- **Two AZs:** the design can keep running if one zone fails.
- **Private app servers:** no direct inbound path from the internet.
- **One NAT gateway per AZ:** managed outbound access, without one AZ depending on the other.
- **Bastion host:** a single entry point for SSH administration.
- **SSH agent forwarding:** the private key stays on my laptop and is never copied to a server.

## Build steps

### 1. VPC
Created with the **VPC and more** wizard: four subnets, an internet gateway, two NAT gateways with Elastic IPs and three route tables.

![VPC creation workflow](images/01-vpc-creation.png)

![VPC resource map](images/02-vpc-resource-map.png)

### 2. Launch template and security group
`project_vpc_LT`: Ubuntu 26.04, `t3.micro`, security group `project_vpc_SG` (TCP 22 and 8000).

![Security group rules](images/03-security-group.png)

### 3. Auto Scaling group
`aws_project_ASG` places instances across both private subnets.

![Auto Scaling group review](images/04-auto-scaling-group.png)

### 4. Bastion access
A bastion in a public subnet, reached from Windows PowerShell:

```powershell
ssh-add "$env:USERPROFILE\Downloads\mykey.pem"
ssh -A ubuntu@<bastion-public-ip>
# then, on the bastion
ssh ubuntu@<private-instance-ip>
```

### 5. Outbound connectivity test
From a private instance (`10.0.141.240`):

```text
$ ping -c 4 8.8.8.8
4 packets transmitted, 4 received, 0% packet loss
```

### 6. Demo application
A static page served with `python3 -m http.server 8000`, viewed from my laptop through an SSH tunnel:

```powershell
ssh -J ubuntu@<bastion-public-ip> -L 8000:localhost:8000 ubuntu@<private-instance-ip>
```

![Demo page served from a private instance](images/05-app-via-ssh-tunnel.png)

## Security hardening (to do)

- [ ] Limit SSH on the app servers to the bastion's security group (created as `0.0.0.0/0`).
- [ ] Limit port 8000 to the load balancer's security group (created as `0.0.0.0/0`).
- [ ] Limit SSH on the bastion to my own IP.
- [ ] Serve only the `demo` folder, not the home directory.

## Next steps

- [ ] Target group (HTTP 8000) with health checks
- [ ] Application Load Balancer across both public subnets
- [ ] Attach the target group to the Auto Scaling group
- [ ] Add the app setup to the launch template user data
- [ ] Rebuild manually with **VPC only**
- [ ] Delete NAT gateways, load balancer and Elastic IPs after the demo
