# D-Link DUB-1312 A1 macOS Ethernet Driver

This open-source driver works with the **D-Link DUB-1312 A1** (DUB1312, USB ID `2001:4a00`) on Apple Silicon. It also supports the Edimax EU-4308 v1.0 and devices with the original ASIX AX88179 USB ID.

| USB adapter | USB vendor and product ID |
| --- | --- |
| Edimax EU-4308 v1.0 and devices with the original ASIX ID | `0b95:1790` |
| D-Link DUB-1312 A1 | `2001:4a00` |

Universal builds target macOS 14+ on Apple Silicon and Intel. The D-Link A1 was tested on macOS 27.0.1 on an Apple M3 Pro. It negotiated a 1 Gbps full-duplex link, obtained an IPv4 address over DHCP, and passed gateway and interface-bound HTTPS checks both in the foreground and after service installation. Two USB receive errors briefly interrupted the link shortly after the service started. The driver recovered. Boot startup and sleep/wake have yet to be verified for this adapter.

## D-Link DUB-1312 A1 setup

1. In System Information, check that the adapter's USB vendor and product IDs are `0x2001` and `0x4a00`.
2. If the official D-Link driver is active, open the D-Link USB Ethernet app, click **Deactivate**, and restart the Mac. The old extension can hold exclusive access to the adapter even when it fails to create an Ethernet interface. After restart, `systemextensionsctl list` should show no `com.dlink.dub.driverkit` entry.
3. Build from this fork with the Xcode Command Line Tools. The D-Link match is in this fork's source.

   ```sh
   git clone https://github.com/Ariannetflix/dlink-dub1312-macos-driver.git
   cd dlink-dub1312-macos-driver
   make
   ```

4. Run the driver in the foreground first. It creates a virtual network interface for the adapter. Both commands require administrator access.

   ```sh
   sudo ./edimax_driver --configure-network
   sudo ./edimax_driver
   ```

5. In **System Settings → Network → AX88179**, check that Ethernet acquires an address. From another Terminal window, confirm HTTPS traffic through Ethernet.

   ```sh
   curl --noproxy '*' --interface 'if!feth0' --max-time 10 -I https://example.com/
   ```

6. Press **Control-C** in the driver window. If the test passed and you want the driver to start at boot, run `make install`. To stop and remove the installed service, run `make uninstall`. If you only ran the foreground test, you can disable its network entry with `sudo ./edimax_driver --disable-network`.

## Edimax EU-4308 upstream binary

The upstream binary supports the original ASIX USB ID. Build from this fork for D-Link support.

1. Download **Edimax-EU-4308-macOS-0.1.2.zip** from [Releases](https://github.com/osxdoc/Edimax_EU-4308_macos/releases/tag/v0.1.2).
2. Extract the complete ZIP. Choose the binary package, not GitHub's **Source code** download.
3. Double-click **Install.command** and enter your administrator password. No Xcode or compiler is needed; the driver starts automatically.
4. Open **System Settings → Network → AX88179**. Use DHCP unless your LAN requires a static address. Existing network settings are preserved.

Keep the extracted folder. To uninstall, double-click **Uninstall.command**. This removes the driver and disables its network service while retaining saved settings.

Optional download verification, with the ZIP and accompanying `.sha256` file in the same folder:

```sh
shasum -a 256 -c Edimax-EU-4308-macOS-0.1.2.zip.sha256
```

## Limitations and troubleshooting

- Experimental BPF/feth implementation; no DriverKit extension.
- Ad-hoc signed, without Apple notarization. If macOS blocks it, follow [Apple's approval instructions](https://support.apple.com/en-us/102445) only if you trust the download.
- DHCP, static IPv4, IPv6, hotplug, install/uninstall, and crash recovery were tested. Intel, older macOS versions, sleep/wake, VPNs, and multi-hour sustained throughput remain untested.

After startup, allow macOS time to configure the connection. For errors, check:

```sh
tail -n 50 /var/log/edimax_driver.log
```

See [release notes](https://github.com/osxdoc/Edimax_EU-4308_macos/releases/tag/v0.1.2) for recovery limits. Do not delete system network preferences or disable SIP.

## Build from source

Requires macOS and Xcode Command Line Tools. If needed, run `xcode-select --install` and complete the installation first.

```sh
git clone https://github.com/Ariannetflix/dlink-dub1312-macos-driver.git
cd dlink-dub1312-macos-driver
make                 # Creates ./edimax_driver for arm64 and x86_64
```

From the same directory:

```sh
make test            # Regression and installer tests
make install         # Build and install; requests administrator access
make uninstall       # Build the cleanup helper and remove the driver
make package         # Binary ZIP and SHA-256 checksum in dist/
```

## License

[MIT](LICENSE).
