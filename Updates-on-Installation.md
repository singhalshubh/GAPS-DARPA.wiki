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
[IMAGE](https://github.com/singhalshubh/GAPS-DARPA/blob/master/output.pdf)
![EMU with steps ready](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2017-38-00.png)

If you get this error in between, either you have changed DISPLAY in closure_env.sh or you have not worked with xhost properly. Configure it in the right way again by following the steps mentioned above.
![Error with CORE start](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2016-28-34.png)

Error being found : Saket's demo shows on orange enclave to run ./apps/orange, but it shows file not found. <br>

But if, I run ./apps/example1 on both,
I get the expected output.
![All numbers printed](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2018-38-59.png)

### June 8
1. Installed the same on dedos14 and works the same as expected.<br>
2. Because Saket's demo was not a part of closure container, which had /opt/closure, there were two options of either running it on dedos14 or replacing examples/example1 with reliable_rpc_examples/example1 of Saket's branch(reliable_rpc). <br> Running on dedos14 and my machine both gives this output : [ALL STEPS RUN WITHOUT ANY ERRORS FROM 1..9f] <br>
![Output on enclaves](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-08%2019-41-34.png) <br>
![Success Install](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-08%2019-41-41.png)

Log file on two enclaves : ![Logs](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-08%2019-52-52.png)

RPCGenerator_ss.py and cle_schema were the two dependencies which had to be in opt/closure first.

