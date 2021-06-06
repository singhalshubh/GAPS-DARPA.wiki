[All the images indicate the success message that you should receive after every command. If you don't get it in the same fashion, please scroll above and check for error indication or missing package : command not found].

<h2>Updates for June 1-5: </h2>  

1. Server issues were taken care of. After rebooting the server, system preferences (in OS, Open settings > System Preferences) changed to suspended, which I configured to never. This means that the server would not go suspended from now on. [RESOLVED]
2. Installation on dedos14 started. Using the gaps docs for installation. 
   https://gaps-closure.github.io/container_deployment.html

mkdir ~/gaps <br>
cd ~/gaps <br>
git clone https://github.com/gaps-closure/dockerfiles <br>
sudo chmod 666 /var/run/docker.sock <br>
cd ~/gaps/dockerfiles <br>
./build.sh closure <br>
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

cd ~/gaps/build/apps/examples/example1  <br>
code . <br>
<click VSCode prompts to reload in container. If it does not, please install Remote Containers Extension by Microsoft and VS Code will pop up the reopen container message.>

<h2>Updates for June 6 : </h2> 

If you encounter this error : <br>
![Error at 9d step](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-05%2017-39-45.png)
Follow the steps below : 
1. Go to the VS code inside the dev Container : CLOSURE and type on the terminal xhost.
2. If xhost is missing, follow : 
    a. sudo apt-get install xorg --> Choose 31 (English US)and 1(EN US Keyboard Layout) <br>
    b. sudo apt-get install openbox
3. On the terminal do xhost + (This will show the access control message)

Proceed with 9d, 9e and 9f to get
You will also get an image illustrating the orange and purple nodes, which you can look it on closer zoom.
![Image pdf](https://github.com/singhalshubh/GAPS-DARPA/blob/master/output.pdf)
![EMU with steps ready](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2017-38-00.png)

If you get this error in between, either you have changed DISPLAY in closure_env.sh or you have not worked with xhost properly. Configure it in the right way again by following the steps mentioned above.
![Error with CORE start](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2016-28-34.png)

Error being found : Saket's demo shows on orange enclave to run ./apps/orange, but it shows file not found.
Diagnosis : 

<h3>ps aux for all nodes : n1...n9 :</h3> 
> ps ax<br>
> ps ax<br>
> ps ax<br>
> ps ax<br>
> ps ax<br>
> ps ax<br>
> ps ax<br>
> ps ax<br>
> n3 > ps ax:<br>
PID TTY      STAT   TIME COMMAND <br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/orange-1 -l /tmp/pycore.37979/orange-1.log -p <br> /tmp/pycore.37979/orange-1.pid -C /tmp/pycore.37979/orange-1.conf <br>
     27 ?        Rs     0:00 ps ax <br>
> n4 > ps ax: <br>
PID TTY      STAT   TIME COMMAND <br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/orange-2 -l /tmp/pycore.37979/orange-2.log -p <br> /tmp/pycore.37979/orange-2.pid -C /tmp/pycore.37979/orange-2.conf <br>
     27 ?        Rs     0:00 ps ax <br>
> n2 > ps ax:<br>
PID TTY      STAT   TIME COMMAND<br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/orange-enclave-gw-P -l /tmp/pycore.37979/orange-enclave-gw-P.log -p /tmp/pycore.37979/orange-enclave-gw-P.pid -C /tmp/pycore.37979/orange-enclave-gw-P.conf <br>
     41 ?        S<l    0:10 qemu-system-x86_64 -nographic -enable-kvm -m 2048 -smp 1 -drive file=/home/closure/gaps/build/src/emu/.snapshots/ubuntu-amd64-orange-enclave-gw-P.qcow2,format=qcow2 -kernel /IMAGES/linux-kernel-amd64-focal -append earlycon console=ttyS0 root=/dev/sda rw -net nic -net tap,ifname=qemutap0,script=no,downscript=no -net nic -net tap,ifname=qemutap1,script=no,downscript=no -net nic -net tap,ifname=qemutap2,script=no,downscript=no -rtc base=2021-06-06T21:56:53+00:00<br>
    121 ?        Rs     0:00 ps ax <br>
> n8 > ps ax:<br>
PID TTY      STAT   TIME COMMAND<br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/purple-1 -l /tmp/pycore.37979/purple-1.log -p <br>/tmp/pycore.37979/purple-1.pid -C /tmp/pycore.37979/purple-1.conf <br>
     27 ?        Rs     0:00 ps ax<br>
> n9 > ps ax:<br>
PID TTY      STAT   TIME COMMAND <br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/purple-2 -l /tmp/pycore.37979/purple-2.log -p /tmp/pycore.37979/purple-2.pid -C /tmp/pycore.37979/purple-2.conf<br>
     27 ?        Rs     0:00 ps ax<br>
> n7 > ps ax:<br>
PID TTY      STAT   TIME COMMAND<br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/purple-enclave-gw-O -l /tmp/pycore.37979/purple-enclave-gw-O.log -p /tmp/pycore.37979/purple-enclave-gw-O.pid -C /tmp/pycore.37979/purple-enclave-gw-O.conf<br>
     40 ?        S<l    0:09 qemu-system-x86_64 -nographic -enable-kvm -m 2048 -smp 1 -drive file=/home/closure/gaps/build/src/emu/.snapshots/ubuntu-amd64-purple-enclave-gw-O.qcow2,format=qcow2 -kernel /IMAGES/linux-kernel-amd64-focal -append earlycon console=ttyS0 root=/dev/sda rw -net nic -net tap,ifname=qemutap0,script=no,downscript=no -net nic -net tap,ifname=qemutap1,script=no,downscript=no -net nic -net tap,ifname=qemutap2,script=no,downscript=no -rtc base=2021-06-06T21:56:53+00:00
    113 ?        Rs     0:00 ps ax<br>
> n5 > ps ax:<br>
PID TTY      STAT   TIME COMMAND<br>
      1 ?        S      0:00 /usr/local/bin/vnoded -v -c /tmp/pycore.37979/orange-purple-xd-gw -l /tmp/pycore.37979/orange-purple-xd-gw.log -p /tmp/pycore.37979/orange-purple-xd-gw.pid -C /tmp/pycore.37979/orange-purple-xd-gw.conf<br>
     52 ?        S      0:00 nc -4 -k -l 10.1.2.1 12345<br>
     53 ?        S      0:00 nc -4 -k -l 10.2.1.1 12346<br>
     54 ?        Rs     0:00 ps ax<br>

<h3> ls inside orange enclave </h3>
![Orange Enclave ls](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2017-57-55.png)


<h2>But if, I run ./apps/example1 on both,</h2><br>
**I get the expected output**!
![All numbers printed](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2018-38-59.png)

