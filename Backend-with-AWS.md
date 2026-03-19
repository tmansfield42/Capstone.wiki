# AWS Infrastructure Setup Guide
### Pi Network Scanner → AWS Backend

This guide covers standing up the AWS infrastructure to receive, process, and store scan data from a Raspberry Pi. The EC2 instance acts as a backend processing server — private, no public exposure, outbound-only internet access.

---

## 1. Setting Up AWS

1. Create an account [aws.amazon.com](https://aws.amazon.com/)
2. Once logged in you want to secure the root account:
   - IAM → Security credentials → Enable MFA
3. Create a user for daily use:
   - IAM → Users → Create user
   - Attach `AdministratorAccess` for an Admin accout
   - Enable MFA
   - Security credentials → Create access key → select **CLI** → Download

---

## 2. Configuring the AWS CLI

**Install:**
```
# Windows
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install
```

**Configure:**
```bash
aws configure
```

<img width="552" height="416" alt="image" src="https://github.com/user-attachments/assets/dfddaacf-7833-48fb-a6f7-702569011f69" />



```
AWS Access Key ID:     <from the learner lab>
AWS Secret Access Key: <from the learner lab>
Default region:        us-east-1
Default output format: json
```




**make the credentials file Read/Write for owner only:**
```bash
chmod 600 ~/.aws/credentials
```
---

## 3. Starting out in AWS

We configured our environment to have two subnets; one public (with the NAT Gateway) and one private for EC2 instances. We're going to create security groups, create a keypair, create a VPC, Subnets, NAT Gateway, IGW, Route Tables and EC2 Instances.


### Create a keypair 

Go to EC2 > Network & Security > Key Pairs > Create key pair

<img width="601" height="611" alt="image" src="https://github.com/user-attachments/assets/8f74484d-7dd0-495c-b4cb-c9d4b32d227f" />

Save the .ppk or .ppm file somewhere safe! 

___

### Create security groups 

Go to EC2 > Network & Security > Security Groups 

<img width="1031" height="638" alt="image" src="https://github.com/user-attachments/assets/faf785b3-5753-4072-a5ee-d1140fac62fe" />


- Name it SG_ProbePoint
- Inbound Rules: 

```
> HTTPS Allow 0.0.0.0/0

> HTTP Allow 0.0.0.0/0

> SSH Allow MyIP/32
```

- Select **Create Security Group**
___

### VPC

For networking you first have to create a VPC. This will create subnets and an IGW

<img width="1498" height="451" alt="image" src="https://github.com/user-attachments/assets/548feb23-56d8-4e68-a65f-4da08c534cd9" />

- Name ```ProbePointVPC```
- IPv4 CIDR ```10.0.0.0/16```
- IPv6 CIDR ```None```
- Tenancy ```default```
- VPC Encryption Control ```None``` (can be changed later)

___

### Subnets

VPC > Subnets > Create a Subnet

<img width="521" height="491" alt="image" src="https://github.com/user-attachments/assets/dee11f19-5fe0-44dc-afd4-cfd04a74c0a7" />


Be sure to choose your VPC and click next

<img width="465" height="583" alt="image" src="https://github.com/user-attachments/assets/1c8f6cf4-b87f-4912-949b-7a956495e354" />


- Availibility zone ```us-east-1```
- IPv4 CIDR Block ```10.0.2.0/24```

Click **Create** and repeat for the public subnet

___

### IGW

VPC > Internet Gateways 

<img width="466" height="394" alt="image" src="https://github.com/user-attachments/assets/c36f97ef-9505-43dd-8332-9f03f6c17355" />


- Name ```ProbePointIGW```
 

Click **Create** and find the IGW you just created in ```Internet Gateways``` choose Actions > Attach to VPC

<img width="527" height="249" alt="image" src="https://github.com/user-attachments/assets/36d1d96d-f168-4b97-b1ff-5f09fdcbc6f3" />

Attach it to ProbePointVPC

___
### Route Tables

You'll need to create a route table for both public and private subnets. Go to VPC > Route Tables

<img width="430" height="385" alt="image" src="https://github.com/user-attachments/assets/48ecc6f5-435f-4bb7-a0ae-42bebe9419cf" />

Attach it to your VPC and name it PrivateRouteTable.


<img width="497" height="156" alt="image" src="https://github.com/user-attachments/assets/7af9e32a-8170-40f2-bd85-74a4afe004b2" />


Right click your newly created Route Table and choose ```Edit Subnet Associations```

Choose the proper subnet (Public subnet for public route table)

<img width="582" height="320" alt="image" src="https://github.com/user-attachments/assets/eaeabfa7-fb89-4303-8c2c-5c75d67c3e86" />


Select **Save Associations** and do the same for the private route table


******   IMPORTANT  ******

On the Public Route Table we're going to give it internet access:

- Select ```PublicRouteTable```
- Go to ```Routes``` click ```edit routes```
- Specify the following:

<img width="749" height="365" alt="image" src="https://github.com/user-attachments/assets/a3ef53c0-bdb4-40ac-bc29-ae9c58720d30" />


- Ensure its targeting the ProbePoint IGW 

- Select **Save Changes**

___

### NAT 

VPC > Nat Gateways > Create a NAT Gateway

- Put it on ProbePointVPC 
- Allocate a Public IP


<img width="586" height="682" alt="image" src="https://github.com/user-attachments/assets/3db00a7a-c7cf-4a56-b1e9-c0b23788fddf" />


Go to VPC > Route Tables > PrivateRouteTable > Edit Routes

<img width="726" height="391" alt="image" src="https://github.com/user-attachments/assets/9afb788f-7252-4fe8-a93d-df3c1183b617" />


- Allow ```local``` traffic from 0.0.0.0/0
- Put it on the NAT Gateway you just created 
- Select **Save Routes**

You can now give a private EC2 instance internet access and is now connected to ssh from a public instance.

___


### EC2 Instance

Go to EC2 > Instances > Launch Instance

- Name ProbePoint
- AMI: ```ami-02dfbd4ff395f2a1b```
- ```t2.micro```
- Key Pair ```ProbePointKeyPair```
- VPC ```ProbePointVPC```
- Subnet ```Public```
- Security Group ```SG_ProbePoint```
- Select **Launch Instance** 

<img width="851" height="693" alt="image" src="https://github.com/user-attachments/assets/c8e84b69-8fc7-42e3-858e-5c541234ec00" />
