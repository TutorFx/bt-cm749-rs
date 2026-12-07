# UGREEN CM749 and Xbox Bluetooth LE on Linux Mint

This fix keeps Classic Bluetooth and Bluetooth LE enabled on the UGREEN CM749 with USB ID `33fa:0010` and device revision `88.91`. It was hardware-tested on Linux Mint 22.3, x86-64, Ubuntu Noble HWE kernel `7.0.0-44-generic`, BlueZ 5.72, and an Xbox Wireless Controller presenting Bluetooth HID ID `045e:0b13`.

| Hardware check | Observed on Mint |
| --- | --- |
| Pairing | LE connection, SMP Secure Connections pairing, encryption and a saved bond. Both sides exchanged identity information. |
| Input | Linux evdev reported an A-button press and release (`BTN_SOUTH`, `0x130`). |
| Controller power cycle | The gamepad disappeared on power-off. After power-on, passive scanning found it, the saved bond encrypted the new link, and evdev reported B (`BTN_EAST`, `0x131`). |
| PC reboot and scanning | Mint loaded both installed modules and reconnected the Xbox. Five discovery cycles covered Classic, LE and dual mode. The USB device and gamepad stayed present. |

**Radio trade-off.** LE Coded PHY, extended advertising and periodic advertising are disabled for this dongle. LE 1M and 2M remain selected. The BlueZ settings below apply to the daemon on the configured kernel, including other LE peripherals and adapters it serves. The tested gamepad settings use device privacy, a 7.5 ms connection interval, zero peripheral latency and a 3 s supervision timeout.

## Check the adapter and kernel

```sh
lsusb -d 33fa:0010
sudo lsusb -v -d 33fa:0010 | grep bcdDevice
uname -r
```

Look for revision `88.91`. The hardware result covers this revision. The module pair also built and installed on `7.0.0-43-generic`. Xbox runtime testing used `-44`. Other revisions, the `33fa:0012` adapter, suspend/resume and other kernel families are outside the tested configuration.

The setup builds unsigned kernel modules. On UEFI machines, check `mokutil --sb-state`. The tested installation used Secure Boot disabled. If you already have a third-party `btusb` or `bluetooth` override, use its own uninstall procedure first. You can see what the next boot would load with `modinfo -n btusb` and `modinfo -n bluetooth`.

## Install

1. Enable source-code repositories for Ubuntu **Noble updates and security** in Mint's Software Sources. The build downloads the exact source version of your installed kernel from authenticated APT indexes. Allow several GB of temporary space in `/var/tmp`.

   ```sh
   sudo apt update
   sudo apt install git build-essential gcc-13 dpkg-dev patch kmod initramfs-tools usbutils mokutil libnotify-bin evtest "linux-headers-$(uname -r)"
   ```

2. Check that the exact source version is available. The final command should print a matching `Version:` line. If your kernel is older than the source in the mirror, install and boot a Mint HWE update with matching headers and source indexes, or use an authenticated Ubuntu snapshot containing the exact version.

   ```sh
   headers="linux-headers-$(uname -r)"
   source_pkg=$(dpkg-query -W -f='${source:Package}' "$headers")
   source_version=$(dpkg-query -W -f='${source:Version}' "$headers")
   apt-cache showsrc --only-source "$source_pkg" | grep -Fx "Version: $source_version"
   ```

3. Clone the repository and run the Mint setup. Keep the checkout for rollback. You can inspect the [kernel patch](cm749.patch), [setup](setup) and [build helper](rebuild) first.

   ```sh
   git clone https://github.com/TutorFx/bt-cm749-rs.git
   cd bt-cm749-rs
   sudo ./mint-hwe/setup install
   ```

   Wait for the success message, then reboot. The installer places both modules under `/lib/modules/<release>/updates/cm749-auto/`. It copies your existing BlueZ settings and changes six keys for the tested configuration. A systemd drop-in selects that copy for kernels with a successful build. Your original `/etc/bluetooth/main.conf` remains available for rollback. For later Bluetooth settings changes on a patched kernel, edit `/usr/local/lib/cm749-updates/main.conf`.

4. After reboot, verify the loaded modules and transports.

   ```sh
   for m in bluetooth btusb; do
       modinfo -n "$m"
       cat "/sys/module/$m/srcversion"
       modinfo -F srcversion "$m"
   done
   sudo btmgmt info
   ```

   Both paths should contain `updates/cm749-auto`. For each module, the loaded and on-disk source versions should match. The adapter's **current settings** should include `powered`, `br/edr`, `le` and `privacy`.

## Verify Xbox pairing, input and reconnect

Disconnect the controller's USB cable. Put the Xbox in pairing mode by holding Pair until the Xbox light flashes rapidly. In an interactive `bluetoothctl` session, select the CM749 if there is more than one adapter. Replace `<Xbox-address>` with the address shown for your controller.

```text
power on
agent on
default-agent
scan le
pair <Xbox-address>
trust <Xbox-address>
scan off
info <Xbox-address>
```

Check for `Paired: yes`, `Bonded: yes` and `Connected: yes`. Run `sudo evtest`, select **Xbox Wireless Controller**, and tap A. Look for an `EV_KEY` press (1) and release (0). Turn the controller fully off, wait five seconds, then turn it on with the Xbox button only. Let it reconnect without scanning, pairing again or issuing a connect command. Reopen `evtest` on the returned gamepad and tap B.

For protocol-level verification, run `sudo btmon` locally during pairing and look for LE Connection Complete, SMP pairing and Encryption Change on the Xbox link. Raw captures can contain bond keys and nearby devices' traffic. Share redacted event names and status codes when reporting problems.

## Kernel updates and recovery

Mint's kernel-image and kernel-header hooks rebuild the pair for each generic kernel release using its exact Ubuntu sources. The build checks the patched header, version flags, imported symbol versions and Bluetooth core exports, then refreshes an existing initramfs. Keep Ubuntu source repositories enabled.

If a future kernel or its source archive is incompatible, the kernel update can finish and the newest kernel stays the normal boot choice. The failure appears in the package output and the system journal. A desktop login on the affected kernel also shows a notification. Use these commands to inspect the failure and retry the build.

```sh
k=$(uname -r)
cat "/var/lib/cm749-updates/$k/failure"
less "/var/lib/cm749-updates/$k/build.log"
sudo /usr/local/lib/cm749-updates/rebuild "$k" retry
```

A successful retry clears the failure record. Reboot to activate the rebuilt modules. If a patch hunk fails against a newer source tree, report the kernel release, source version and failed hunk.

## Uninstall

Run these commands from the checkout.

```sh
sudo ./mint-hwe/setup uninstall
sudo reboot
```

This removes the managed module overrides, per-kernel BlueZ links, update hooks and desktop notification. It rebuilds module indexes and existing initramfs images for affected installed kernels. Saved Bluetooth bonds and build logs are retained. The next boot uses the distribution modules and your original BlueZ settings.

## Why this takes two modules

On the tested CM749, suppressing Coded PHY alone still allowed an extended scan-enable timeout (`0x2042`). The USB driver selects legacy LE scanning and connection creation, suppresses extended advertising, and lets Linux handle private addresses with basic scan filters. That keeps the host and dongle on a consistent LE command set.

The legacy connection then exposed a second failure. Immediately after the Xbox connected, the dongle returned Controller Busy (`0x3a`) to the optional LE remote-features query. The core patch lets this specific outgoing link finish setup. SMP pairing and encryption still run. The two modules share the new quirk definition and must be built and loaded together.

The legacy-command approach and Controller Busy handling were previously reported by Ernesto Salvetti for this Barrot revision. This Mint backport also handles host privacy and the scanner filter capabilities used in the Xbox tests. [Linux Bluetooth patch series and discussion](https://lists.openwall.net/linux-kernel/2026/10/31/649)
