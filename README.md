# vprofile-terraform-aws

**AWS infrastructure with Terraform**

Terraform code that builds the whole re-architected vProfile environment on AWS: the network, the managed backend services and Elastic Beanstalk.

```mermaid
flowchart TB
    subgraph vpc[VPC: 3 public + 3 private subnets, NAT gateway]
        bastion[Bastion host: public subnet]
        eb[Elastic Beanstalk: Tomcat]
        rds[(RDS MySQL)]
        ec[ElastiCache Memcached]
        mq[Amazon MQ RabbitMQ]
    end
    user[User] --> eb
    bastion -->|initialise database| rds
    eb --> rds & ec & mq
```

## What Terraform creates

- **VPC** (with the `terraform-aws-modules/vpc` module) across 3 availability zones, with public and private subnets, a single NAT gateway and DNS support
- **Security groups** for the Beanstalk load balancer, the bastion host, the Beanstalk instances and the backend
- **RDS** MySQL, **ElastiCache** Memcached and **Amazon MQ** RabbitMQ in the private subnets
- **Elastic Beanstalk** application and environment (Tomcat 10, Corretto 21) with load balancing and auto scaling
- **Bastion host** that uses file and remote-exec provisioners to load the database schema into RDS
- **Key pair** from my own SSH public key
- **Remote state** in S3 (`backend.tf`)

## Files

```text
providers.tf, backend.tf   AWS provider and S3 state
vars.tf                    Region, zones, CIDR ranges, names and credentials
vpc.tf                     Network
secgrp.tf                  Security groups
backend-services.tf        RDS, ElastiCache and Amazon MQ
bean-app.tf, bean-env.tf   Elastic Beanstalk
bastion-host.tf            Bastion and database initialisation
templates/db-deploy.tmpl   Database set-up script
keypairs.tf                SSH key pair
```

## Run it

```bash
ssh-keygen -f vprofilekey        # key pair used by the bastion host (kept out of Git)
terraform init
terraform plan
terraform apply
```

Change the S3 bucket in `backend.tf`, your IP address in `vars.tf`, and the passwords before using it. `terraform destroy` removes everything.

## Credit

I built this project while following Imran Teli's **Decoding DevOps** course on Udemy. The vProfile application and the starting scripts come from the course's [vprofile-project](https://github.com/hkhcoder/vprofile-project) repository (branch `terraform-project`).
