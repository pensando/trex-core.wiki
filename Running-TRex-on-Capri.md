## Initial Setup
1. Install the capri driver on the host. Follow the [link](https://github.com/pensando/sw/wiki/Building-And-Installing-Drivers).
2. Copy `penctl.token` from `sw/iota/scripts/penctl.token` to `/home`.
3. Copy `penctl` from `sw/nic/build/aarch64/iris/capri/bin/penctl` to `/home`.
4. Reset the capri to factory default using command `penctl -a /data/penctl.token system factory-default`. This will delete any stale configuration left on the NIC from previous runs.
5. Reboot the server.

## Copy Trex bundle






