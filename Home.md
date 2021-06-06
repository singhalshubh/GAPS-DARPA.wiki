Updates for June 1-7

1. Server issues were taken care of. After rebooting the server, system preferences changed to suspended, which I configured to never. This means that the server would not go suspended from now on. [RESOLVED]
2. Installation on dedos started. Using the gaps docs for installation. 
   https://gaps-closure.github.io/container_deployment.html

mkdir ~/gaps
cd ~/gaps
git clone https://github.com/gaps-closure/dockerfiles
sudo chmod 666 /var/run/docker.sock
cd ~/gaps/dockerfiles
./build.sh closure 
![Closure Success](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2015-42-45.png)
./build.sh eop1dev
![Eop1dev Success](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2015-42-50.png)
./build.sh eop1
![Eop1 started](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2015-42-55.png)
![Eop1 Success](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2016-06-57.png)

./qemu-build-vm-images.sh -a amd64 -d focal -k focal -s 20G -o /IMAGES
![QEMU First Image Success](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2017-09-16.png)
./qemu-build-vm-images.sh -a amd64 -d focal -k focal -s 20G -o /IMAGES -u
![QEMU Second Image Success](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2017-20-17.png)

cd ~/gaps/build/apps/examples/example1
code .
<click VSCode prompts to reload in container. If it does not, please install Remote Containers Extension by Microsoft and VS Code will pop up the reopen container message.>

![Error at 9d step](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2017-39-45.png)
