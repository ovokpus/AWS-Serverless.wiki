# Configuring the AWS CLI

We’re going to use the AWS CLI to access AWS resources from the command line rather than the AWS console. If you don’t already have it installed, follow [the official directions for your system](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html). Then, configure a profile named awsbootstrap using a newly generated Access Key ID and Secret Access Key, as described in [the AWS documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).

```bash
aws configure --profile awsbootstrap
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-east-1
Default output format [None]: json

# We can test our AWS CLI configuration by listing the EC2 instances in our account.
aws ec2 describe-instances --profile awsbootstrap
```

Now that we have the AWS CLI working, we could write a bunch of scripts that call the various AWS API commands to automate the process for setting up our infrastructure. But that would be very brittle and complicated. Luckily, there’s a better way.

# Infrastructure as code
Infrastructure as code is the idea of using the same processes and tools to update your infrastructure as you do for your application code. We will now start defining our infrastructure into files that can be linted, schema-checked, version controlled, and deployed without manual processes. Within AWS, the tool for this is CloudFormation.

We’ll use the AWS CLI to submit infrastructure updates to CloudFormation. Although we could interact with CloudFormation directly from the AWS CLI, it is easier to write a script containing the necessary parameters. We’ll call the script `deploy-infra.sh` and use it to deploy changes to our CloudFormation stack. A stack is what CloudFormation calls the collection of resources that are managed together as a unit.


```shell
#!/bin/bash

STACK_NAME=awsbootstrap 
REGION=us-east-1 
CLI_PROFILE=awsbootstrap

EC2_INSTANCE_TYPE=t2.micro # free tier

# Deploy the CloudFormation template
echo -e "\n\n=========== Deploying main.yml ==========="
aws cloudformation deploy \
  --region $REGION \
  --profile $CLI_PROFILE \
  --stack-name $STACK_NAME \
  --template-file main.yml \
  --no-fail-on-empty-changeset \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \ 
    EC2InstanceType=$EC2_INSTANCE_TYPE
```

The stack name is the name that CloudFormation will use to refer to the group of resources it will manage. The `main.yml` file is the CloudFormation template that we will use to define our infrastructure.

Parameter Overrides: These correspond to the input parameters in the template that we’ll write next.

Before we move on, let’s make our helper script executable.

```bash
chmod +x deploy-infra.sh
```

Now it’s time to start creating our CloudFormation template. It uses the following three top-level sections.

Parameters
These are the input parameters for the template. They give us the flexibility to change some settings without having to modify the template code.

Resources
This is the bulk of the template. Here is where we define and configure the resources that CloudFormation will manage for us.

Outputs
These are like return values for the template. We use them to make it easy to find some of the resources that CloudFormation will create for us.

We’re going to name our template file main.yml. There will be other template files later, but they will all be referenced from here. This file will become quite large, so let’s start by sketching out its high-level structure.


The parameter names we’ll use in the template will need to match the parameters we used in the `deploy-infra.sh` script. For now, we have EC2InstanceType. We will add other parameters throughout the book. EC2AMI is a bit special. We use the AWS SSM provided value that specifies the [most up-to-date AMI](https://aws.amazon.com/blogs/compute/query-for-the-latest-amazon-linux-ami-ids-using-aws-systems-manager-parameter-store/).

The first resource that we’re going to define is our security group. This functions like a firewall for the EC2 instance that we’ll create. We need to add a rule to allow TCP traffic to port 8080 (to reach our application) and to port 22 (for SSH access).

The next resource we’ll create is an IAM role, which our EC2 instance will use to define its permissions. At this point, our application doesn’t need much, as it isn’t using any AWS services yet. For now, we will grant our instance role full access to AWS CloudWatch, but there are [many other managed polices](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html), which you can choose based on what permissions your application needs.

Next, we’ll create an instance profile to tie our IAM role to the EC2 instance that we’ll create. Now it’s time to create our final resource, the EC2 instance itself.

Next, let’s fill in the UserData section for the EC2 instance. This allows us to [run commands on our instance when it launches](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html).





```yml
AWSTemplateFormatVersion: 2010-09-09

Parameters:
  EC2InstanceType:
    Type: String
  EC2AMI:
    Type: "AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>"
    Default: "/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2"

Resources:
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: !Sub "Internal Security group for ${AWS::StackName}"
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: !Ref AWS::StackName

  InstanceRole:
    Type: "AWS::IAM::Role"
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          Effect: Allow
          Principal:
            Service:
              - "ec2.amazonaws.com"
          Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/CloudWatchFullAccess
      Tags:
        - Key: Name
          Value: !Ref AWS::StackName

  InstanceProfile:
    Type: "AWS::IAM::InstanceProfile"
    Properties:
      Roles:
        - Ref: InstanceRole

  Instance:
    Type: AWS::EC2::Instance
    CreationPolicy:
      ResourceSignal:
        Timeout: PT15M
        Count: 1
    Metadata:
      AWS::CloudFormation::Init:
        config:
          packages:
            yum:
              wget: []
              unzip: []
    Properties:
      ImageId: !Ref EC2AMI
      InstanceType: !Ref EC2InstanceType
      IamInstanceProfile: !Ref InstanceProfile
      Monitoring: true
      SecurityGroupIds:
        - !GetAtt SecurityGroup.GroupId
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe

          # send script output to /tmp so we can debug boot failures
          exec > /tmp/userdata.log 2>&1 

          # Update all packages
          yum -y update

          # Get latest cfn scripts; https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html#cfninit
          yum install -y aws-cfn-bootstrap

          # Have CloudFormation install any files and packages from the metadata
          /opt/aws/bin/cfn-init -v --stack ${AWS::StackName} --region ${AWS::Region} --resource Instance 

          cat > /tmp/install_script.sh << EOF 
            # START
            echo "Setting up NodeJS Environment"
            curl https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash

            # Dot source the files to ensure that variables are available within the current shell
            . /home/ec2-user/.nvm/nvm.sh
            . /home/ec2-user/.bashrc

            # Install NVM, NPM, Node.JS
            nvm alias default v12.7.0
            nvm install v12.7.0
            nvm use v12.7.0

            # Download latest code, unzip it into /home/ec2-user/app
            wget https://github.com/<username>/aws-bootstrap/archive/master.zip 
            unzip master.zip
            mv aws-bootstrap-master app

            # Create log directory
            mkdir -p /home/ec2-user/app/logs

            # Run server
            cd app
            npm install
            npm start
          EOF

          chown ec2-user:ec2-user /tmp/install_script.sh && chmod a+x /tmp/install_script.sh
          sleep 1; su - ec2-user -c "/tmp/install_script.sh" 

          # Signal to CloudFormation that the instance is ready
          /opt/aws/bin/cfn-signal -e $? --stack ${AWS::StackName} --region ${AWS::Region} --resource Instance

        # ...
      Tags:
        - Key: Name
          Value: !Ref AWS::StackName

Outputs:

```