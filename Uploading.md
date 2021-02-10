After you've successfully configured the project to match your setup, you're ready to upload the program to your board.

### Sections
- [Serial](#serial)
- [OTA](#ota)

## Serial

To upload using serial, ensure you have selected the correct build environment in `user_config.ini`.

For most users, leaving the config option `serial_port` empty should work, as PlatformIO will try to automatically detect the port.
If, however, you have multiple valid devices connected, you should specify which port you wish to upload to.
If using PlatformIO IDE, you should be able to navigate to `PIO Home/Devices` to find a list of available ports.

**After that, remember to set `use_ota` to `false`.**

Finally, just run the project's `upload` task.
After a successful upload, the next boot of the device should render ArduRGB usable.

## OTA

To upload using OTA, remember to first ensure your device supports [ArduinoOTA](https://github.com/jandrassy/ArduinoOTA#supported-micro-controllers).

### First Install

If this is your first time installing ArduRGB on your device, setup the following configuration in `user_config.ini`:
- `use_ota`: `false`.
- `ota_password`: Whatever password you want to use to authenticate future OTA uploads.
- `wifi_ssid`: The SSID of the Wi-Fi network to connect to if using Wi-Fi.
- `network_password`: The password of the network to connect to.

You're going to need to upload the program through serial, so remember to configure your serial settings.

To upload the OTA capable program, instead of running the project's `upload` task, run the `flash_ota` task for your desired board `pio run --target flash_ota`. Alternatively, if you have PlatformIO IDE installed, just navigate to your desired environment in the tasks explorer, then run `Flash OTA` under the `Custom` category.

### Updating Firmware OTA

If you've already run through the first install procedures, you can now update the program using OTA.

Inside `user_config.ini`, you'll need to set the following options:
- `use_ota`: `true`.
- `ota_port`: The IPv4 address of your device.
- `ota_password`: The device's OTA password you set during the first install.
- `wifi_ssid`: The SSID of the Wi-Fi network to connect to if using Wi-Fi.
- `network_password`: The password of the network to connect to.

Ensure your device is powered on with a reliable power source, and connected to the same network as the device you're using to upload the program.

After this setup, just run the project's `upload` task.

*Note, if you upload a program without OTA support, you'll need to re-do the first install procedure.*