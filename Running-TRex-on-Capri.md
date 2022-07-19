## One time set up needed to run TRex on Capri
1. Reserve a testbed and make sure the OS version is `Ubuntu 20.04.2`
2. Get the `penctl.token` from `sw/iota/scripts/penctl.token`
3. Then put the `penctl.token` in the `/home/` directory 
4. Next, use this command to reset to factory default due to any stale configuration in the testbed
5. Reboot the server 
5. Get the capri driver then put it at the `/` directory on your testbed
6. Run this command to install the driver, `sudo /naples/nodeinit.sh  --image /naples/drivers-linux-eth.tar.xz`


***

## Steps needed to run TRex on Capri
_Before running this, please make sure you have completed the **One Time Set Up Section Above**_