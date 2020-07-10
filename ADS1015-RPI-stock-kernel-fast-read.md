To get ADC conversion results at maximum speed we can either
1. Set single-shot mode and each time send request and read samples.
2. Set continuous mode and constantly poll results.
3. Set continuous mode with *conversion ready pin* and trigger read after each finished conversion.

Method 3 gives us fastest transaction on relatively slow I2C bus and lowest processor load.
Connection to RPI is typical with addition of *conversion ready (alert)* signal.


![ADS1015 rpi connection](https://raw.githubusercontent.com/phryniszak/ads1015/master/images/ADS1015_rpi_alert.png)

Stock kernel *ti-ads1015.ko* module can be used in theory in this configuration as it is uses iio buffer function *iio_push_to_buffers_with_timestamp* which can be trigger by external signals. Unfortunately RPI kernel module is compiled without IIO_SYSFS_TRIGGER and IIO_INTERRUPT_TRIGGER so it is not possible to create trigger for this buffer. Also *ti-ads1015.ko* trigger callback function *ads1015_trigger_handler* is not optimal as in each read of ADS1015 adc result in started by reading configuration register and then reading adc.