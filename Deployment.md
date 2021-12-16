# Deployment System
* Website will be deployed and managed through an AWS EC2 Ubuntu server
* Tim is primary deployment officer, Nate is backup
* Nate has .pem file key in order to access server

[Deployed Website](http://aaiaa.crabdance.com:5000)

# Updating Deployed Code
* Planning to update Wednesdays, Saturdays, or before review if needed 9:00 PM
 **To Update:**
* First with .pem file key in new folder by itself, type cmd into location bar to open command prompt
* In Intellij, change app.run at bottom of main.py to app.run(host='0.0.0.0', debug=False) from app.run(debug=True)
   * Will make it so you won't be able to run on local machine
* Final Push
1. "ssh -i "TeamAAIAA.pem" ubuntu@ec2-54-151-16-191.us-west-1.compute.amazonaws.com" (not a link just copy/paste)
2. "cd flask"
3. "cd Team-Aaiaa-Project-Tri-2"
4. "ps -ax"
5. "kill -9 ____" _find main.py in list (use process id on the left for blank space after -9)_
6. "git fetch --all"
7. "git reset --hard origin/main"
8. "virtualenv flask"
9. "cd .."
10. "source bin/activate"
11. "cd Team-Aaiaa-Project-Tri-2"
12. "pip3 install -r requirements.txt"
13. "sudo apt update"
14. "sudo apt upgrade"
15. "python main.py &"
16. "ctrl + d and close"
* In Intellij, change app.run at bottom of main.py to app.run(debug=True) from app.run(host='0.0.0.0', debug=False) and push after done with deployment to be able to run locally again