Connecting to Instance
ssh -i "keyfile.pem" ubuntu@ec2-xx-xx-xxx-xx.compute-1.amazonaws.com

might need to use chmod 400 keyfile.pem to ensure its unreadable to others for ssh to work

To upload files-
scp -i key.pem file.txt ubuntu@ec2-xx-xx-xxx-xx.compute-1.amazonaws.com:~/dest


 