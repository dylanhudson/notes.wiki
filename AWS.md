Connecting to Instance
ssh -i "keyfile.pem" ubuntu@ec2-xx-xx-xxx-xx.compute-1.amazonaws.com

might need to use chmod 400 keyfile.pem to ensure its unreadable to others for ssh to work

To upload files-
scp -i key.pem file.txt ubuntu@ec2-xx-xx-xxx-xx.compute-1.amazonaws.com:~/dest


Setting up GPU drivers-

excellent article for ubuntu 14.4 p2.16xlarge:
https://medium.com/@iraklis/running-hashcat-in-amazons-aws-new-16-gpu-p2-16xlarge-instance-9963f607164c
This same method worked for me on the p2.xlarge fine. 

 