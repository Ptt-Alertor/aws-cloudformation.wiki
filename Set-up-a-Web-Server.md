## Set up EC2

### Create Key Pairs

* Enter `Key Pairs` Page
* Create Key Pairs
* Save pem file in local ~/.ssh/
* [Amazon EC2 Key Pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)

### Launch EC2

1. Enter `Instances` Page
1. Launch Instance
    1. Check `Free Tier Only`
    1. Choose Amazon Linux AMI (HVM), SSD Volume Type
1. Choose t2.micro
1. Set Network
  1. Choose default VPC
  1. Create Subnet
  1. Enable `Auto-assign Public IP`
1. Create IAM Role
  1. AWS Service
  1. EC2
1. Add Volumn
    * 30 GB of EBS General Purpose (SSD) for free tier
1. Add Tag
    * Key: Project
    * Name: your-project-name
1. Configure Security Group
    * SSH for anywhere
1. Assign Key Pairs
    * Choose we created in the previous step

### Connect by SSH

* Go to Instances Page
* Click `Connect` to show How to
* Example

  ```
  ssh -i "my-key-pair.pem" ec2-user@ec2-35-100-200-200.us-west-2.compute.amazonaws.com
  ``` 

### Create Elastic Load Balancer

### Create Auto Scaling

### Additional

* [Tutorial: Create a Web Server and an Amazon RDS Database](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/TUT_WebAppWithRDS.html)
* [Linux AMI Virtualization Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/virtualization_types.html)
* [Best Practices for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)