[CLOSED]
Error being found : Saket's demo shows on orange enclave to run ./apps/orange, but it shows file not found. <br>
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
     54 ?        Rs     0:00 ps ax

<h3> ls inside orange enclave </h3>
![Orange Enclave ls](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2017-57-55.png)

<h2> But if, I run ./apps/example1 on both,</h2>
**I get the expected output!** <br>
![All numbers printed](https://github.com/singhalshubh/GAPS-DARPA/blob/master/Screenshot%20from%202021-06-06%2018-38-59.png)

SOLVED : This is the new change reflected by Mike and we have to run ./apps/example 1 on both to see the expected output.