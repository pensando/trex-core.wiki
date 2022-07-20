## One time set up needed to run TRex on Capri
1. Reserve a testbed and make sure the OS version is `Ubuntu 20.04.2`
2. Get the `penctl.token` from `sw/iota/scripts/penctl.token`
3. Then put the `penctl.token` in the `/home/` directory 
4. Next, use this command `penctl -a /data/penctl.token system factory-default` in the capri console to reset to factory default due to any stale configuration in the testbed
5. Reboot the server 
5. Get the capri driver then put it at the `/` directory on your testbed
6. Run this command to install the driver, `sudo /naples/nodeinit.sh  --image /naples/drivers-linux-eth.tar.xz`


***

## Steps needed to run TRex on Capri
_Before running this, please make sure you have completed the **One Time Set Up Section Above**_
1. Open up one terminal and `cd` into the `/trex-core/scripts/` directory, and run the command `./t-rex-64 -c 4 -i --astf`. This starts up TRex with ASTF mode and 4 cores. Note that you can also set the verbosity by using `-v <verbosity level>`, and the higher the value, the more debug information it gets printed. You can see a more detailed stats by pressing the 't' key.
2. Open up another terminal and `cd` into `/trex-core/scripts/` directory, and run the command `./trex-console`. Once the trex-console opens up, then you can run this command to send traffic `start -f astf/http_manual_commands.py -d 100 -m 10000`. Note that -d represents the duration of sending the traffic in seconds, and the -m means multiplier, i.e. how many packets you want to send per second here we have 10000 packets per second traffic for 100 seconds. 


***

## Detailed command line arguments explanation:
* If you want to run STL mode with 8 cores, then you can use the command `./t-rex-64 -c 8 -i`
* If you have a specific configuration for TRex other than the default `/etc/trex_cfg.yaml`, you can use this flag to tell TRex to use this configuration instead, `--cfg`
* If you want to send traffic in STL mode, you can use `start -f stl/udp_1pkt_simple.py -m 15mpps`, this will send 15 million packets per second traffic. 
* If you want to change the packet that is used to generate traffic, you can go into `/stl/` or `/astf/` folder to pick the one you want or add your own python file. 
* In the trex-console, you can pause the traffic by using the command `pause` note that this command it's only supported when duration `-d` is not enabled
* In the trex-console, you can resume the traffic by using the command `resume` note that this command it's only supported when duration `-d` is not enabled 
* In the trewx-console, you can also stop the traffic by using the command `stop`



