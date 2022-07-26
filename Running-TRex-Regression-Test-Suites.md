### Running Regression Test
To run the regression test, please follow the steps below:

1. cd into `/scripts/` dir
2. Run TRex daemon: `sudo ./trex_daemon_server start`
3. Make sure you have setup yaml files in the `./automation/regression/setups/` dir,  [if not see here for reference ](https://github.com/pensando/trex-core/wiki/Running-TRex-Regression-Test-Suites#trex-regression-test-setup-config-reference)
4. Run ASTF regression: `./run_regression --python3 --cfg ./automation/regression/setups/<new dir> --astf`. _Replace `astf` with `stl` ro tun stl regression, the default is full regression_


### TRex Regression Test Setup Config Reference
You will need to create a folder under `./automation/regression/setups/`, and in this folder you will create two files, `benchmark.yaml` which will allow you to specify benchmarks for the test, and `config.yaml` will allow you to specify things like host ip, number of cores, etc. 

See below for references on these two files. 


> `config.yaml`
```
trex:
  hostname       : 10.8.109.7
  cores          : 5
  modes          : ['loopback'] 

  # interfaces: ['0000:14:00.0']
  # port_info:
  #       - ip: 1.1.1.1
  #         default_gw: 2.2.2.2


  ### TRex configuration:
# hostname        - can be DNS name or IP for the TRex machine for ssh to the box
# is_dual         - should the TRex inject with -p ?
# version_path    - path to the TRex version and executable
# cores           - how many cores should be used
# latency         - rate of latency packets injected by the TRex
# modes           - list of modes (tagging) of this setup (loopback, virtual etc.)
# 	  * loopback  - Trex works via loopback. Router and TFTP configurations may be skipped.
#     * VM        - Virtual OS (accept low CPU utilization in tests, latency can get spikes)
#     * virt_nics - NICs are virtual (VMXNET3 etc.)

### Router configuration:
# hostname       - the router hostname as apears in ______# cli prefix
# ip_address     - the router's ip that can be used to communicate with
# image          - the desired imaged wished to be loaded as the router's running config
# line_password  - router password when access via Telent
# en_password    - router password when changing to "enable" mode
# interfaces     - an array of client-server pairs, representing the interfaces configurations of the router
# configurations - an array of configurations that could possibly loaded into the router during the test. 
#                  The "clean" configuration is a mandatory configuration the router will load with to run the basic test bench

### TFTP configuration:
# hostname       - the tftp hostname
# ip_address     - the tftp's ip address
# images_path    - the tftp's relative path in which the router's images are located

### Test_misc configuration:
# expected_bw    - the "golden" bandwidth (in Gbps) results planned on receiving from the test
```

> `benchmark.yaml`
```
###############################################################
####           TRex benchmark configuration file           ####
###############################################################
############### ASTF ################


profiles:
  - name: astf/http_manual_commands.py
    multiplier          : 20000
    cores               : 10
    bw_per_core         : 25
    bypass_result       : 1


############### STL ################
# profiles:
#   - name: stl/udp_1pkt_simple.py 
#       kwargs              : {packet_len: 64, stream_count: 1000}
#       cores               : 10
#       bw_per_core         : 25
#       bypass_result       : 1

test_CPU_benchmark:
    profiles:
      - name            : stl/udp_1pkt_simple.py 
        kwargs          : {packet_len: 64, stream_count: 1000}
        cpu_util        : 1
        bw_per_core     : 1

# test_CPU_benchmark:
#     profiles:
#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 64}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 64, stream_count: 10}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 64, stream_count: 100}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 64, stream_count: 1000}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 128}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 256}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 512}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 1500}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 4000}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 9000}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 9000, stream_count: 10}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_for_benchmarks.py
#         kwargs          : {packet_len: 9000, stream_count: 100}
#         cpu_util        : 1
#         bw_per_core     : 1


#       - name            : stl/imix.py
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 64}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 128}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 256}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 512}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 1500}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 4000}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_1pkt_tuple_gen.py
#         kwargs          : {packet_len: 9000}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/pcap.py
#         kwargs          : {ipg_usec: 2, loop_count: 0}
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/udp_rand_len_9k.py
#         cpu_util        : 1
#         bw_per_core     : 1

#       - name            : stl/hlt/hlt_udp_rand_len_9k.py
#         cpu_util        : 1
#         bw_per_core     : 1


# test_all_profiles :
#         mult          : "5%"
#         skip          : ['udp_rand_len_9k.py', 'udp_inc_len_9k.py']



```