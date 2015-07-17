#EC2 dashboard using Brainard / RTB account
# Launch instance ubuntu, t2.micro, 100GB storage, all TCP from my IP, render-toolbox keypair
# ip was 54.68.1.92

# terminal A
# ssh to AWS instance and install Docker with support for large containers
ssh -i render-tooblox.pem ubuntu@54.68.1.92
sudo apt-get update
sudo apt-get -y install linux-image-extra-$(uname -r)
sudo sh -c "wget -qO- https://get.docker.io/gpg | apt-key add -"
sudo sh -c "echo deb http://get.docker.io/ubuntu docker main\ > /etc/apt/sources.list.d/docker.list"
sudo apt-get update
sudo apt-get -y install lxc-docker
sudo docker info
# should show Storage Driver: aufs

# terminal A
# docker image with ssh server 
# from https://blog.docker.com/2013/07/docker-desktop-your-desktop-over-ssh-running-inside-of-a-docker-container/
sudo docker build -t ninjaben/docker-desktop git://github.com/rogaha/docker-desktop.git
sudo docker images
# should show ninjaben/docker-desktop
CONTAINER_ID=$(sudo docker run --mac-address=e4:ce:8f:60:8f:0a -d -P ninjaben/docker-desktop)
echo $CONTAINER_ID
# it was d38c012e46045cd3ff8b05033e2362a842c0f94b94e247e55760618a3e1989a1
echo $(sudo docker logs $CONTAINER_ID | sed -n 1p)
# it was oeShoh2eis6j
sudo docker port $CONTAINER_ID 22
# it was 32768

# terminal B
# push matlab installer and license file into docker container from local workstation
# manually download matlab installer on local workstation from http://www.mathworks.com/downloads/select_release?mode=gwylf
# manually download license file for e4:ce:8f:60:8f:0a Linux from email or wherever
scp -P 32768 ~/Downloads/matlab_R2015a_glnxa64.zip docker@54.68.1.92:/home/docker/matlab_R2015a_glnxa64.zip
scp -P 32768 ~/Downloads/license.lic docker@54.68.1.92:/home/docker/license.lic

# terminal B
# ssh to docker container from local workstation, try for a gedit window 
ssh -Y docker@54.68.1.92 -p 32768
sudo apt-get install gedit
gedit
# should see a gedit window on local machine (ignore warnings, wait several seconds)
sudo df -h
# should show about 77GB free space on rootfs

# terminal B
# run the matlab installer
cd /home/docker
unzip matlab_R2015a_glnxa64.zip -d /home/docker/matlab-installer
cd matlab-installer
sudo ./install
# account dhb@psych.upenn.edu
# designated computer license
# default install folder
# all products
# yes, symbolic links
# let 'er rip!
# don't activate yet (some options will be missing...don't know why)
sudo matlab
# should prompt for activation (with additional options)
# activate manually with /home/docker/license.lic
# should be able to play matlab!
matlab -nodesktop -nosplash -r "eye(42),quit"

# terminal A
# commit the docker image for reuse
sudo docker commit $CONTAINER_ID ninjaben/matlab:activated
# push the docker image to Docker Hub for reuse
sudo docker push ninjaben/matlab:activated

#EC2 dashboard
# save an AMI of this EC2 instance for reuse
# terminate this EC2 instance
