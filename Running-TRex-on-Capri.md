## Initial Setup
1. Install the capri driver on the host. Follow the [link](https://github.com/pensando/sw/wiki/Building-And-Installing-Drivers).
2. Copy `penctl.token` from `sw/iota/scripts/penctl.token` to `/data` on the capri console.
3. Reset the capri to factory default using command `penctl -a /data/penctl.token system factory-default` on the capri console. This will delete any stale configuration left on the NIC from previous runs. 
      > _**note**: if this command did not work you will need to copy `penctl` from `sw/nic/build/aarch64/iris/capri/bin/penctl` to `/data` on the capri console._
4. Reboot the server.
5. Run this command to reinstall the driver `sudo /naples/nodeinit.sh --image /naples/drivers-linux-eth.tar.xz`

## Copy Trex bundle
1. Go to this [link](https://github.com/pensando/trex-core/releases/tag/v2.87-pen.1) and download the `v2.87-pen.1` trex bundle. 
2. Copy the bundle over to the `/home/` dir on the host. 

## Limitations
* We are currently seeing some ierrors with STL mode, and this has an impact over all performance of trex application in STL mode and we are actively investigating this. [See the issue here. ](https://github.com/pensando/trex-core/issues/3) We believe the issue is happening due to the lack of `rte_flow` support, the capability to install a filter which will drop all the rx packets for STL mode.
* We are also seeing some keep alive drops with UDP protocol in ASTF mode. [See the issue here. ](https://github.com/pensando/trex-core/issues/4) 

## Testing results(Capri VS. Mellanox)
* [See this link for the testing results on overall performance with Capri and Mellanox in STL and ASTF mode.](https://docs.google.com/spreadsheets/d/1F7DXoT7hhnPJMcPiaUE7yZ_gYaz8d-9C7sDpg7tEyE0/edit?usp=sharing) 

    > OS: `Ubuntu 20.04.2 LTS (Focal Fossa)`

    > Driver: `net_ionic_pci`

    > Trex bundle version: `v2.87-pen.1` 
    
    > DPDK Version: `DPDK 20.02.0`

    > Firmware Version: `1.28.2-E-93`

    > Software Pipeline: `iris` 

 



