### Running Regression Test
To run the regression test, please follow the steps below:

1. cd into `/scripts/` dir
2. Run TRex daemon: `sudo ./trex_daemon_server start`
3. Make sure you have setup yaml files in the `./automation/regression/setups/` dir,  [if not see here for reference ](https://github.com/pensando/trex-core/wiki/TRex-Regression-Test-Setup-Config-Reference)
4. Run ASTF regression: `./run_regression --python3 --cfg ./automation/regression/setups/<new dir> --astf`. _Replace `astf` with `stl` ro tun stl regression, the default is full regression_


### TRex Regression Test Setup Config Reference