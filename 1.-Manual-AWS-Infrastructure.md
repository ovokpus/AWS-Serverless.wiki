# Hosting our application

We’re going to use the AWS console to create the minimal resources necessary to get our application running in our AWS account.

Create an EC2 Instance - `t2.micro` (free tier)

![image](https://user-images.githubusercontent.com/64817005/171305711-c3aaf1d1-62fa-43d4-848b-2304d2bd5661.png)

![image](https://user-images.githubusercontent.com/64817005/171305863-27c020bd-055c-40aa-8344-a7a977494f47.png)

# Running our application

Connect to Instance using SSH via the usual methods. Then run the following commands:

```bash
sudo yum -y update # Updates the installed yum packages

# Use nvm to install node
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash

# Ensure nvm is available
. ~/.nvm/nvm.sh

# install LTS version of node, and not latest, which might cause breaking errors
nvm install 16

# Proceed to install application
mkdir logs

# Replace <username> with your GitHub user name. Use GitHub’s archive to download the latest version of our application
curl -sL https://github.com/<username>/aws-bootstrap/archive/master.zip --output master.zip
unzip master.zip
mv aws-bootstrap-master app
cd app
npm install
npm start
curl localhost:8080
# Output: Hello World

```
At this point, if you copy the Public DNS (IPv4) from Figure 6 (See the sixth slide in the above slideshow), you should be able to point your web browser to `http://<public_dns>:8080` and see the “Hello World” message from our application.

Congratulations! We now have our application running in the cloud. However, our infrastructure is not yet fault-tolerant or scalable. And it’s not particularly easy to configure again, either. But we’ll get there, step by step, in the following sections.

📝 At this point, you may also want to set up [billing alerts with CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html) to help you monitor your AWS charges and to remind you if you forget to decommission any experiments you have performed using your AWS account.
