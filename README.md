# IQOS Scope

A web page that reads an IQOS ILUMA over a USB cable and shows its battery, sensors and lifetime counters. There is nothing to install: it uses WebHID, the browser API for talking to USB devices with your permission.

![The dashboard connected to a simulated device](docs/dashboard.png)

The screenshot uses a simulated device: the serial number and all values are invented.

**Live:** https://iqos-scope-seven.vercel.app · **Article:** https://sabriezz.dev/work/iqos-usb-reverse-engineering/

## What it shows

- Serial number, a family code and the raw firmware bytes
- Battery, voltage, a raw reading that rises with the temperature of the heating element, errors, and whether a stick is inserted
- Lifetime counters: sticks, puffs and heating time
- Settings: brightness, vibration, FlexPuff, FlexBattery, autostart and pause
- An estimate of the money spent, from the pack price you type in

## How it works

The device is a USB HID device with a vendor-defined protocol. Every request is a short packet on report `0x3F`: a length, a target (`0xC0` or `0xC9`), a two-byte command and a CRC-8. The page sends one request at a time and matches each reply to its command. It only reads: it does not change any setting.

I worked out the protocol from the official Android app and from tests on two devices. Some command bytes come from [V-VX/iqos](https://github.com/V-VX/iqos), an open-source tool for IQOS over Bluetooth.

## Run it

Use Chrome or Edge on a computer. Safari and Firefox do not support WebHID.

```sh
python3 -m http.server 8787
```

Open http://localhost:8787, connect the IQOS with a USB cable, press "Connect IQOS" and choose it in the browser's list.

## Privacy

What the page reads from the device stays in the browser. The page loads its font from Google Fonts.

## Limits

- The dashboard was tested on an IQOS ILUMA i ONE. Other models may not show every field.
- The meaning of some fields is inferred from tests, not from documentation.
- Not affiliated with Philip Morris International.

## License

[MIT](LICENSE)
