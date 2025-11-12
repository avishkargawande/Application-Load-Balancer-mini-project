
# Application Load Balancer mini project




## Introduction

This project demonstrates how to deploy an Application Load Balancer (ALB) in AWS by launching three EC2 instances and creating three target groups. The instances represent Home, Laptop, and Mobile servers. The ALB is then configured to distribute traffic across these targets. Finally, the DNS name of the load balancer is copied and tested to verify traffic distribution.
##  Architecture overview

1. Three EC2 Instances
*  Each instance runs Apache web server.
* User Data script customizes the index.html page with unique content (Home, Laptop, Mobile).


 2. Target Groups
 * Three target groups are created, one for each instance.Each 
 * EC2 instance is registered to its respective target group.

 3. Application Load Balancer
 * ALB is created and attached to the target groups.
 * The ALB DNS name is used to test traffic distribution.

## Steps to Implement

# Step-1.Launch EC2 Instances

* Launch 3 instances (Home, Laptop, Mobile).
* Select Amazon Linux AMI.
* Choose t3.micro (Free Tier).

[![Screenshot-2025-09-17-135928.png](https://i.postimg.cc/k4ryckws/Screenshot-2025-09-17-135928.png)](https://postimg.cc/4K5t42DH)

 #### Add user data Script(for each instance)

####  Add the following script in User Data while launching home instance:


[![Screenshot-2025-09-17-131907.png](https://i.postimg.cc/dtQgryh1/Screenshot-2025-09-17-131907.png)](https://postimg.cc/K4V9y4rS)

#### Add the following script in User Data while launching laptop instance:

[![Screenshot-2025-09-17-133544.png](https://i.postimg.cc/s22pJ3p5/Screenshot-2025-09-17-133544.png)](https://postimg.cc/RWj6S5p0)

#### Add the following script in User Data while launching mobile instance:

[![Screenshot-2025-09-17-135903.png](https://i.postimg.cc/VN3dbw4f/Screenshot-2025-09-17-135903.png)](https://postimg.cc/HJ9pfffR)




## Step-2 Create Target Groups 

Create 3 target groups in AWS console. Register each EC2 instance to its respective target group

[![Screenshot-2025-09-17-142031.png](https://i.postimg.cc/65mwQ0Mw/Screenshot-2025-09-17-142031.png)](https://postimg.cc/fJm12x4g)


##  Step-3 Create Application Load Balancer 

 Go to EC2 → Load Balancers → Create Application Load Balancer.(such as ALB) then Attach the 3 target
 groups. Configure listener (HTTP:80) to forward requests.

 [![Screenshot-2025-09-18-201516.png](https://i.postimg.cc/fbGWHvGD/Screenshot-2025-09-18-201516.png)](https://postimg.cc/WD7Pz0pH)

 ##  Step-4 Test the Load Balancer

  Copy the DNS name of the ALB. then Open in browser → refresh multiple times. You should see responses
 from Home, Laptop, and Mobile alternately.

 [![Screenshot-2025-09-17-143714.png](https://i.postimg.cc/T3yJgdGF/Screenshot-2025-09-17-143714.png)](https://postimg.cc/gxWhPPxH)

 ##  Expected Output:-

  Hitting ALB DNS name in the browser:

###   This is server: Home Instance :

[![Screenshot-2025-09-18-202709.png](https://i.postimg.cc/4xLNkG9f/Screenshot-2025-09-18-202709.png)](https://postimg.cc/w1NdLS2Z)

### This is server: Laptop Instance :

[![Screenshot-2025-09-17-143956.png](https://i.postimg.cc/2SqgyNt8/Screenshot-2025-09-17-143956.png)](https://postimg.cc/Bj0m7ksd)

### This is server: Mobile Instance:

[![Screenshot-2025-09-17-143936.png](https://i.postimg.cc/J02PCGM3/Screenshot-2025-09-17-143936.png)](https://postimg.cc/Pv1mmfLN)



 

## Summary

 In this project, we deployed an Application Load Balancer (ALB) on AWS to distribute traffic across
 three EC2 instances: Home, Laptop, and Mobile. Each instance was launched with a User Data script to install
 Apache and serve a custom webpage. Three target groups were created, with each instance registered to its
 respective group.
 An Application Load Balancer was set up and configured with a listener on HTTP (port 80) to forward requests
 to the target groups.The DNS name of the ALB was tested in a browser, and the output showed alternating
 responses from Home, Laptop, and Mobile instances, confirming successful load balancing