#Connecting to Instance
ssh -i "keyfile.pem" ubuntu@ec2-xx-xx-xxx-xx.compute-1.amazonaws.com

might need to use chmod 400 keyfile.pem to ensure its unreadable to others for ssh to work

To upload files-
scp -i key.pem file.txt ubuntu@ec2-xx-xx-xxx-xx.compute-1.amazonaws.com:~/dest


Setting up GPU drivers-

excellent article for ubuntu 14.4 p2.16xlarge:
https://medium.com/@iraklis/running-hashcat-in-amazons-aws-new-16-gpu-p2-16xlarge-instance-9963f607164c
This same method worked for me on the p2.xlarge fine. 
and this one explains more in depth:
https://n0ur5blog.wordpress.com/2017/05/11/howto-crack-hashes-faster-in-the-cloud/

#WorkSpaces
Installing mysql- temporary root password is set during install. It can be found in the server logs in /var/log/mysqld.log



-- Setting up a GNU parallel pipeline with EC2 nodes --
1. Configure EC2 instance and ensure security group rules are configured to allow ssh from the correct ip.
2. Install parallel (in this case, I'm using Ubuntu) "sudo apt-get update && sudo apt-get install parallel"
3. CD to location of key file, and run "seq 10 | parallel --sshlogin 'ssh -i "my_keyfile.pem" user@**.1**.1**.1**' echo"  to test the connection by echoing back the numbers 1-10. 
