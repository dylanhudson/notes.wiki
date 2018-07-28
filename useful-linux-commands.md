# **search and replace text-**
sed 's/current/new/' feep.txt


# **network**
ifconfig -a :for verbose TCP/IP info
or ip a s on Kali

for current TCP/IP connections and which ports are listening
netstat -tualn 

when sshing, set ServerAliveInterval to maintain connection - useful when running long processes on cloud machines.
e.g. ssh -o ServerAliveInterval=60 myname@myhost.com

# **utility**
cat
grep
touch

extract with tar
tar -xvf file.tar

create bootable drive for rPi
dd if=rpi-ubuntu.img of=/dev/sdb


copying files
scp -i keyfile.pem file.txt user@server.com:~/directory_destination