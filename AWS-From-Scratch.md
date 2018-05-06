Learn DevOps on AWS Free tier

https://aws.amazon.com/free/

## Overview

1. Register
1. Create IAM Group and User
1. Set up a Web Server
    * EC2 (Elastic Compute Cloud)
    * EBS (Elastic Block Store)
    * ELB (Elastic Load Balancer)
    * Auto Scaling
    * VPC (Virtual Private Cloud)
      * VPC
      * Subnet
      * Network ACL
      * Security Group
1. Create SNS for notification
    * SNS Topic
    * SNS Subscription
1. Set CI/CD
    * CodeCommit
    * CodeDeploy
    * CodeBuild
    * CodePipeline
1. Set RDS (Relational Database Service)
1. Monitor
    * Cloudwatch
    * Alarm with SNS
    * Elasticsearch
1. Containerize
    * ECS (Elastic Container Service)
1. Infrastructure as a Code
    * CloudFormation
1. SSL
    * Route53 (Domain Name Service)
    * ACM (AWS Certificate Manager)
    * ELB
1. CDN
    * Cloudfront
1. Optional
    * Beanstalk

## Register

1. Register a free tier account

## Add Self an IAM User

### Create Group

1. Get into IAM
1. Create a Group for Administrator, give a group name you like, like Administrator
1. Attach Policy `AdministratorAccess` to this group

### Create User

1. Add User for yourself
1. Give yourself all `Access Type`
1. Add this user to `Administrator` Group
1. Login from `IAM users sign-in link` by this IAM User
1. Manipulate Services by this user, not the root account

### Additional

* [Understand Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
* [Policy Example](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html)
* [IAM Best Practice](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

## Set up a Web Server

### Set up EC2

#### Create Key Pairs

* Create Key Pairs
  * [Amazon EC2 Key Pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
* Save pem file in local ~/.ssh/

#### Launch EC2

1. Choose EC2 Service
1. Launch Instance, choose Amazon Linux AMI (HVM), SSD Volume Type
1. Choose t2.micro
1. Create VPC, Subnet
1. Create IAM Role
1. Add Volumn
    * 30 GB of EBS General Purpose (SSD) for free tier
1. Add Tag
    * Key: Project
    * Name: your-project-name
1. Configure Security Group
    * SSH for anywhere
1. Assign Key Pairs
    * Choose we created in the previous step

#### Connect by SSH

* Go to Instances Page
* Click Connect to show How to

### Additional

* [Linux AMI Virtualization Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/virtualization_types.html)
* [Best Practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)

### Create EBS

### Create ELB

### Create Auto Scaling
1. Naming the sample application, choose `PHP` as our platform and start with `Sample Application`
1. **Click Configuration More Options**
1. Try choose `Custom Configuration` and click modify on each panel
1. Read every field in each panel, try to understand the meaning, and how to control in [free tier](aws.amazon.com/free)
1. Choose back to `Low Cost` and click `Create app`
1. Waiting for creating to finish, and access sample web page by `subdomain.region.elasticbeanstalk.com.`
1. Follow [AWS Quick Start](https://docs.aws.amazon.com/quickstarts/latest/webapp/welcome.html) to try and understand more.

## Setting Services for Real App

### Upgrade Instance

* In beanstalk Configuration Page, Choose Instances to modify
* Upgrade EC2 instance to t2.micro
  * free tier
    > 750 hours per month of Linux, RHEL, or SLES t2.micro instance usage
* Set [EBS (Amazon Elastic Block Storage)](https://aws.amazon.com/ebs/) for your instance
  * free tier
    > 30 GB of Amazon Elastic Block Storage in any combination of General Purpose (SSD) or Magnetic, plus 2 million I/Os (with EBS Magnetic) and 1 GB of snapshot storage*
* Try to connect ec2 instance by SSH
  * Set EC2 key pair
    * [Amazon EC2 Key Pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
  * Set EC2 Key Pair in Beanstalk Configuration `security` section
  * Check port 22 open for public in EC2 security group and Network ACL
* (optional) Try best practices
  * [Best Practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)

### Auto Scaling

To add a Load Balancer, we have to enable load balancing

* In beanstalk Configuration Page, Choose Capacity to modify
* Change Type to `Load Balanced`, Follow step in docs: [Environment Types](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features-managing-env-types.html#using-features.managing.changetype)
* Setting for free tier
  * Instances max:1, min:1
  * Scaling Trigger aims to keep at least 1 healthy host

### Add Load Balancer

* In beanstalk Configuration Page, Choose Load balancer to modify
* Create a Classic Load Balancer for free tier
  * [Configuring a Classic Load Balancer](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environments-cfg-clb.html)
  * Test Access Web Page by ELB endpoint

## CI/CD

https://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-without-cli.html

https://docs.aws.amazon.com/codecommit/latest/userguide/how-to-connect.html?icmpid=docs_acc_console

https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-simple-codecommit.html

https://www.quora.com/How-do-I-make-AWS-CodeDeploy-to-use-AWS-CodeCommit-as-a-Git-repo

### CodeCommit (Git Server)

https://aws.amazon.com/tw/codecommit/pricing/

* Create a repository on CodeCommit
* [Set SSH on IAM]()
* Write a simple web static page as home page
* Add project with git version control

### RDS (SQL Database)

**We don't want use Beanstalk integrated database because it's not for production use**
─ [Adding a Database to Your Elastic Beanstalk Environment](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.db.html)

* Choose RDS Service
* Create RDS SQL database, choose one Database Engine you like
  > * 750 Hours per month of db.t2.micro database usage (applicable DB engines)
  > * 20 GB of General Purpose (SSD) database storage
  > * 20 GB of storage for database backups and DB Snapshots
* Check `Only enable options eligible for RDS Free Usage Tier`
* Set everything 
* Try to connect database from ec2
* Write a simple app that could get query result from database and show on web page

## Set up by Beanstalk

Beanstalk is easy to deploy a simple app, but hard to integrate with other services and customize settings.

1. Get into [AWS Beanstalk](https://aws.amazon.com/tw/elasticbeanstalk/)
1. Get Started
1. Naming the sample application, choose `PHP` as our platform and start with `Sample Application`
1. **Click Configuration More Options**
1. Try choose `Custom Configuration` and click modify on each panel
1. Read every field in each panel, try to understand the meaning, and how to control in [free tier](aws.amazon.com/free)
1. Choose back to `Low Cost` and click `Create app`
1. Waiting for creating to finish, and access sample web page by `subdomain.region.elasticbeanstalk.com.`
1. Follow [AWS Quick Start](https://docs.aws.amazon.com/quickstarts/latest/webapp/welcome.html) to try and understand more.

### Upgrade Instance

* In beanstalk Configuration Page, Choose Instances to modify
* Upgrade EC2 instance to t2.micro
  * free tier
    > 750 hours per month of Linux, RHEL, or SLES t2.micro instance usage
* Set [EBS (Amazon Elastic Block Storage)](https://aws.amazon.com/ebs/) for your instance
  * free tier
    > 30 GB of Amazon Elastic Block Storage in any combination of General Purpose (SSD) or Magnetic, plus 2 million I/Os (with EBS Magnetic) and 1 GB of snapshot storage*
* Try to connect ec2 instance by SSH
  * Set EC2 key pair
    * [Amazon EC2 Key Pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
  * Set EC2 Key Pair in Beanstalk Configuration `security` section
  * Check port 22 open for public in EC2 security group and Network ACL


### Auto Scaling

To add a Load Balancer, we have to enable load balancing

* In beanstalk Configuration Page, Choose Capacity to modify
* Change Type to `Load Balanced`, Follow step in docs: [Environment Types](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features-managing-env-types.html#using-features.managing.changetype)
* Setting for free tier
  * Instances max:1, min:1
  * Scaling Trigger aims to keep at least 1 healthy host

### Add Load Balancer

* In beanstalk Configuration Page, Choose Load balancer to modify
* Create a Classic Load Balancer for free tier
  * [Configuring a Classic Load Balancer](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/environments-cfg-clb.html)
  * Test Access Web Page by ELB endpoint

### RDS (SQL Database)

**We don't want use Beanstalk integrated database because it's not for production use**
─ [Adding a Database to Your Elastic Beanstalk Environment](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.managing.db.html)

* Choose RDS Service
* Create RDS SQL database, choose one Database Engine you like
  > * 750 Hours per month of db.t2.micro database usage (applicable DB engines)
  > * 20 GB of General Purpose (SSD) database storage
  > * 20 GB of storage for database backups and DB Snapshots
* Check `Only enable options eligible for RDS Free Usage Tier`
* Set everything 
* Try to connect database from ec2
* Write a simple app that could get query result from database and show on web page
