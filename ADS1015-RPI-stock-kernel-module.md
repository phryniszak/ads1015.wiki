To load iio ADS1015 kernel module we have to add overlay to config.txt

    # ads1015
    dtoverlay=ads1015

In kernel 4.19 there are two kernel modules with *ads1015* aliases and in result kernel tries to load both of them. One is for *hw* and second for [iio](https://wiki.analog.com/software/linux/docs/iio/iio) interface. We are interested in *iio* module.

    [ 19.948873] ads1015 1-0048: hwmon_device_register() is deprecated. Please convert the driver to use hwmon_device_register_with_info().
    [ 20.323253] Error: Driver 'ads1015' is already registered, aborting...
    [ 20.646936] Error: Driver 'ads1015' is already registered, aborting...
    [ 21.076265] Error: Driver 'ads1015' is already registered, aborting...
    [ 21.238670] Error: Driver 'ads1015' is already registered, aborting...

We can fix this by removing ads1015.ko and leaving ti-ads1015.ko or by blacklisting:

    $ sudo sh -c "echo blacklist ads1015 > /etc/modprobe.d/blacklist-ads1015.conf"

It should be fixed in Raspberry Pi 5.4 kernel [https://github.com/raspberrypi/linux/issues/3674](https://github.com/raspberrypi/linux/issues/3674).

To verify that ADS1015 module is loaded check it with lsmod

    $ lsmod | grep ads1015
    ti_ads1015 20480 0
    kfifo_buf 16384 1 ti_ads1015
    industrialio 90112 2 ti_ads1015,kfifo_buf

IIO subsystem resides in in */sys/bus/iio/devices/iio* directory. Most likely we have only ADS1015 module and listed as device0. 

    pi@raspberrypi:/sys/bus/iio/devices/iio:device0 $ ls -ali
    total 0
    16972 -rw-r--r-- 1 root root 4096 Jul  9 23:55 current_timestamp_clock
    16958 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0_raw
    16956 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0_sampling_frequency
    16957 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0_scale
    16970 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0-voltage1_raw
    16968 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0-voltage1_sampling_frequency
    16969 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0-voltage1_scale
    16967 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0-voltage3_raw
    16965 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0-voltage3_sampling_frequency
    16966 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage0-voltage3_scale
    16955 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage1_raw
    16953 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage1_sampling_frequency
    16954 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage1_scale
    16964 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage1-voltage3_raw
    16962 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage1-voltage3_sampling_frequency
    16963 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage1-voltage3_scale
    16952 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage2_raw
    16950 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage2_sampling_frequency
    16951 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage2_scale
    16961 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage2-voltage3_raw
    16959 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage2-voltage3_sampling_frequency
    16960 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage2-voltage3_scale
    16949 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage3_raw
    16947 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage3_sampling_frequency
    16948 -rw-r--r-- 1 root root 4096 Jul  9 23:55 in_voltage3_scale
    16971 -r--r--r-- 1 root root 4096 Jul  9 23:55 name
    16946 -r--r--r-- 1 root root 4096 Jul  9 23:55 sampling_frequency_available
    16945 -r--r--r-- 1 root root 4096 Jul  9 23:55 scale_available

We can see that write access to all elements its reserved for root but we still can read it.
Lets try read in_voltage0_raw:

    $ watch -n 1 cat /sys/bus/iio/devices/iio\:device0/in_voltage0_raw

Now lets try to change PGA scale. Available scales we can see in *scale_available* file

    $ cat /sys/bus/iio/devices/iio:device0/scale_available
    3 2 1 0.5 0.25 0.125

To change it we have to login as root:

    # echo 0.125 > /sys/bus/iio/devices/iio:device0/in_voltage0_scale

The same way we can experiment with sampling frequency
