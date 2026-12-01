## 0.2.2

* Fix: `UsbSerialPort.write` with a `timeout` shorter than a millisecond
  waited forever, because the platform takes whole milliseconds and 0 means
  no limit. Such a timeout now counts as one millisecond, and any other
  timeout is rounded up instead of down.
* Fix: a negative write `timeout` also waited forever; it now fails with
  `SerialError.invalidArgument`.
* More tests for `SerialConfig` (ranges, `toString`, `copyWith`) and
  `UsbDevice` (ids, equality across a replug).

## 0.2.1

* Fix: release builds of apps on Flutter 3.50 (AGP 9.3) failed in the
  plugin's `lintVitalAnalyzeRelease` task, where Android lint crashes on the
  Javadoc of the vendored drivers. The plugin now skips that lint step.
* API docs for the rest of the public API: `Parity`, `StopBits`,
  `FlowControl.none`, the `SerialConfig`, `UsbDevice` and `UsbDeviceEvent`
  fields, `UsbSerialPort.device` and `portIndex`. `SerialConfig.copyWith`
  now says that it cannot set `dtr` or `rts` back to null.

## 0.2.0

* `SerialPort`, `SerialException` and `SerialError` moved to the new
  package serial_port_core, which this package exports, so that
  bluetooth_serial_next shares them; imports stay the same.
* Breaking: `SerialError` has three new values for Bluetooth (`adapterOff`,
  `notPaired`, `connectionFailed`; a USB port never reports them), so a
  `switch` over it needs a default. `SerialException.fromPlatform` is gone;
  use `SerialException.fromCode`.

## 0.1.0

* First release: USB serial on Android with usb-serial-for-android 3.11.0
  inside the plugin (no JitPack). FTDI, CP210x, CH34x, PL2303 and CDC-ACM
  devices; device list, permission dialog, line settings and flow control,
  DTR/RTS and the other control lines, break, buffer purge, received data as
  a stream, plug and unplug events, the device that started the app, and
  `SerialException` with a `SerialError` for every failure.
* Reads with 16 queued USB requests and writes in bulk transfers of up to
  16 KB: about 820 KB/s in and 550 KB/s out with an ESP32-S3 on a Xiaomi
  14T Pro.
