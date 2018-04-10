# AWS From Scratch

## Register and IAM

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

### Optional

* [Understand Policy](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)
* [Policy Example](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html)
* [IAM Best Practice](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

## Learning Basics from AWS Beanstalk

1. Get into [AWS Beanstalk](https://aws.amazon.com/tw/elasticbeanstalk/)
1. Get Started
1. Naming the sample application, choose `PHP` as our platform and start with `Sample Application`
1. **Click Configuration More Options**
1. Try choose `Custom Configuration` and click modify on each panel
1. Read every field in each panel, try to understand the meaning, and how to control in [free tier](aws.amazon.com/free)
1. Choose back to `Low Cost` and click `Create app`
1. Waiting for creating to finish, and access sample web page by `subdomain.region.elasticbeanstalk.com.`
1. Follow [AWS Quick Start](https://docs.aws.amazon.com/quickstarts/latest/webapp/welcome.html) to try and understand more.
