To read ADS1015 adc conversion result we need I2C bus transaction with: 
- slave address (write 8 bits)
- pointer (write 8 bits)
- value (read 16 bits)

Subsequent reading can be faster:

>  If repeated reads from the same register are desired, there is no need to continually send the Address Pointer register, because the ADS101x store the value of P[1:0] until it is modified by a write operation.

![ADS1015 I2C read sequence](https://github.com/phryniszak/ads1015/raw/master/images/ADS1015_read_seq.png)

With maximum speed 3300 ksps we need minimum speed (8+8+16)*3300=106 kbit/s and with shorter transaction (8+16)*3300=79 kbit/s. We can see that Standard I2C speed 100 kbit/s is to slow and more suitable is 400 kbit/s in the Fast-mode or 1 Mbit/s in Fast-mode Plus. ADS1015 can work with speed up to 3 Mbit/s.