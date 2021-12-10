# Deployment System
* Website will be deployed and managed through an AWS EC2 Ubuntu server
* Tim is primary deployment officer, Nate is backup
* Nate has .pem file key in order to access server


# Updating Deployed Code
* Planning to update daily either in class or after school
* **To Update:**
* "cd flask"
* "cd Team-Aaiaa"
* "ps -ax"
* "kill -9" _main.py (use process id on the left)_
* "git fetch --all"
* "git reset --hard origin/main"
* "virtualenv flask"
* "cd .."
* "source bin/activate"
* "python main.py &"
* "ctrl + d and close"