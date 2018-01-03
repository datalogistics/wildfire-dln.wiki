### Download and flash image

 * NOTE: The image will expand to fill the SD card capacity on first reboot.  You should reboot the RPI3 once more, manually, after the filesystem expands to ensure that the ibp_server starts correctly.
 * RPI3 raspbian default user: `pi` and password `raspberry`

```
wget http://kanar.open.sice.indiana.edu/images/wdln_rpi3_ferry_v1-1.img.xz
xzcat wdln_rpi3_ferry_v1-1.img.xz | sudo dd of=</dev/XXX> bs=64k
```

### Default configuration

 * eth0 (wired ethernet) is configured with IP 192.168.1.90/24
 * wlan0 is configured using hostapd and broadcasts `WDLN` SSID
   * The wifi subnet is `192.168.7.0/24`
   * The ferry is reachable at `192.168.7.1` or `wdln-ferry-00`
   * WPA2 password: `raspberry`

 * IBP Server starts automatically
   * Use [libdlt](https://github.com/datalogistics/libdlt) or [dlt-java-client](https://github.com/datalogistics/dlt-java-client) to make use of the depot directly
   * The depot is configured to use 32G max of the SD flash storage
   * The max data preservation duration in the config is currently 30 days

 * A MapServer is installed and enabled by default
   * `http://wdln-ferry-00/maps` is the target URL
   * No content is configured or exposed via MapServer

 * A web directory mirrors the available IBP Server data
   * `http://wdln-ferry-00/web`

 * A UNIS instance tracks the metadata of the files stored on the image
   * `http://wdln-ferry-00:9000/exnodes?fields=name,size,selfRef`

 * A DLN Ferry Agent (dln_ferry) starts on boot to control the RPI3 upload/download behavior.  The agent starts in "local" mode by default, which means it does not try to contact a remote UNIS instance for configuration.  The agent simply listens for files uploaded to the ibp_server and UNIS instance (http://wdln-ferry-00:9000) and exposes them in the `/depot/web` directory.


