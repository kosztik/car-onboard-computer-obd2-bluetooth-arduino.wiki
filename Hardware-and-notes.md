# Car onboard computer with Arduino

# AT24C02 Data Storage Module EEPROM Memory Module 2.7-5.5V I2C IIC Interface
[[https://i.ibb.co/f1jsPtN/s-l500.jpg]]


[Stackoverflow](https://stackoverflow.com/questions/47823243/can-read-write-eeprom-address-however-can-only-read-write-first-memory-page/47829869#47829869)
[arduino stackexchange](https://arduino.stackexchange.com/questions/34244/storing-data-on-at24c02-eeprom-chips-with-arduino)

# Arduino AD keyboard


[[https://i.ibb.co/9Ts5Mb0/p.jpg]]
[arduino forum](https://forum.arduino.cc/index.php?topic=436540.0)

# HC-05 Bluetooth module
# module A
[[https://i.ibb.co/9yT680Q/s-l1600.jpg]]
# module B
[[https://i.ibb.co/V3w7N9P/1258-20-1-300x300.jpg]]

Enter command mode: high on KEY pinout. Very important to set communication speed to 38400bps because command mode talks in this speed, BUT Arduino to the serial monitor MUST still on 9600bps

[set up based on this article](https://www.instructables.com/id/Setting-Up-Bluetooth-HC-05-With-Arduino/)

For some reason, this Bluetooth module (A) can't be worked well for me. The pair was a success, but the link always failed. 

So I switched this version of Bluetooth (B) HC-05 module:

It has a small button to enter AT mode. In AT mode it needs just a next few commands:<br />
AT+PSWD=1234 # set up the right password<br />
AT+INIT<br />
AT+PAIR=12,34,56789c72,20 (,20 means 20 second timeout)<br />
AT+BIND=12,34,56789c72<br />
AT+LINK=12,34,56789c72<br />
note: capital letters must be used!!!
After switched back from AT mode, and typed ATI command, the ELM was answered to me, so the first trial was successful!

I used this connection for both
[[https://i.ibb.co/74qpCJR/Bluetooth-HC-05-with-Arduino-bb.png]]


# I2C serial interface 1602 16x2 Character LCD

Address: 0x27

used library: LiquidCrystal I2C by Frank de Brabander version 1.1.2
