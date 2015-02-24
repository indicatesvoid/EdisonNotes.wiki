# Initial setup
By default, the Linux distro that runs on the Edison (Yocto) boots up a bluetooth daemon on start that broadcasts its own GATT server, conflicting with any custom Bluetooth dispatching you may wish to do. To do anything of note, it will have to be disabled:

    rfkill unblock bluetooth
    killall bluetoothd
    hciconfig hci0 up

Some people offer a 'more permanent' solution that permanently disables the bluetooth daemon by running

    systemctl disable bluetooth

But this does not consistently work for me, so I recommend placing the 3 commands above in a script that will run on boot.

# Creating Bluetooth services with Bleno and Noble in Node.js
Two Node.js addons provide a fairly easy API for creating custom Bluetooth services.
[Bleno](https://github.com/sandeepmistry/bleno) is an addon for creating BLE peripherals.
[Noble](https://github.com/sandeepmistry/noble) is an addon for creating BLE centrals.

Both addons have a good examples folder that show the API for creating services and characteristics.
The pros to this approach is that it is very extensible and low-level, allowing one to create exactly the services and characteristics needed for a given task rather than dealing with the multiple levels of abstraction provided by boards such as the RedBearLabs module (sending opcodes and data and parsing that data on the other end is not required, instead, you read/write directly to characteristics). You can also set up 'Notify' characteristics that send out a BLE message when a certain criteria is met, which can be subscribed to by your app.

As an added bonus, it is super easy to set the broadcasting name of the bluetooth device via this method.

Bleno can also be used to turn the Edison into a small iBeacon [fairly simply.](http://rexstjohn.com/lets-turn-intel-edison-into-an-ibeacon/)

#iOS caching
iOS 8 automatically caches all services upon first connecting to a BLE device. Therefore, if you change your services/characteristics, you won't see the changes unless you reboot your phone.

Consider implementing a software workaround for this in any iOS 8 apps, such as the one [detailed here](http://stackoverflow.com/a/21530533/3923775).

# Useful links
[Implementing a BLE device in Bleno](http://blog.cmgresearch.com/2014/05/18/raspberry-pi-btle-device/)
[Some notes from Intel on implementing BLE support in C/C++](https://software.intel.com/en-us/articles/connecting-to-intel-edison-from-android-with-bluetooth-le-ble)