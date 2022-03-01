# Deployment System
* Website will be deployed and managed through an AWS EC2 Ubuntu server
* Tim is primary deployment officer, Nate is backup
* Nate has .pem file key in order to access server

[Deployed Website](https://aaiaa.crabdance.com)

# Updating Deployed Code
* Planning to update Wednesdays, Saturdays, or before review if needed 9:00 PM
 **To Update:**
1. log in to aws.amazon.com 
2. connect to instance and go to EC2 Instance Connect and connect
3. cd /Team-Aaiaa... press tab to fill rest
3. git pull
4. ps -ax 
5. kill -9 _(number to the left of /home/ubuntu...)_