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


-- Building FSy instances in amazon linux--
//install parallel
$ (wget -O - pi.dk/3 || lynx -source pi.dk/3 || curl pi.dk/3/ || fetch -o - http://pi.dk/3 ) > install.sh
sh install.sh
//install FUSE for mounting the s3 bucket
sudo amazon-linux-extras install epel
sudo yum install s3fs-fuse
//install inotify
sudo yum install inotify-tools
//mount s3 bucket (make password file first) https://cloud.netapp.com/blog/amazon-s3-as-a-file-system
s3fs threat-research.enzoicdev.com ~/s3-threat-research -o use_path_request_style



#WorkSpaces
Installing mysql- temporary root password is set during install. It can be found in the server logs in /var/log/mysqld.log



-- Setting up a GNU parallel pipeline with EC2 nodes --
1. Configure EC2 instance and ensure security group rules are configured to allow ssh from the correct ip.
2. Install parallel (in this case, I'm using Ubuntu) "sudo apt-get update && sudo apt-get install parallel"
3. CD to location of key file, and run "seq 10 | parallel --sshlogin 'ssh -i "my_keyfile.pem" user@**.1**.1**.1**' echo"  to test the connection by echoing back the numbers 1-10. 
