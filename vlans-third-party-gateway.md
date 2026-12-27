# VLANs and DHCP Guarding with a third-party gateway

For UniFi switches and access points behind a non-UniFi router (MikroTik, pfSense,
OPNsense), where that router does the routing, DHCP and firewall.

Based on Network 11.1.65 on UniFi OS Server 6.0.24. Menu names may differ between
versions. Addresses below are examples.

## Example plan

| Network | VLAN ID | Gateway and DHCP server |
|---|---|---|
| Management | untagged | 10.0.50.1 |
| Production | 100 | 10.0.100.1 |
| Staff | 110 | 10.0.110.1 |

## 1. Management stays on Default

If the router sends management **untagged** on the trunk, UniFi already carries it in
its **Default** network (shown as VLAN 1), whatever VLAN ID the router uses inside.

Do not add that VLAN ID to UniFi as well. UniFi would send it tagged, the router would
not accept it, and devices moved to it could lose the controller.

## 2. Add the other VLANs

1. **Settings > Networks > Create New**.
2. Enter the name and VLAN ID. With no UniFi gateway, the network is saved as
   **VLAN Only Network**.
3. Check **DHCP Guarding**, which is on by default for new networks (next step).
4. Select **Create**.

Switches may show **Getting Ready** for a short time while they apply the change.

## 3. DHCP Guarding

Guarding blocks every DHCP server except the trusted one. A new network is prefilled
with a trusted server such as `192.168.2.1`. If you leave it, your router's DHCP can be
blocked and clients end up with a `169.254.x.x` address.

1. Select **Clear** to remove the prefilled address.
2. Enter the router's address **in that VLAN**, for example `10.0.110.1`.
3. Select **Add**, check that it is listed, then save.

### Known problem: the form can show the wrong address

Seen on Network 11.1.65: when a saved network is reopened, the form can show the
prefilled address again and offer **Apply Changes**, although the right one is stored.
Applying then saves the wrong address.

- Only looking? Close with **Cancel** or **X**.
- Changing something? Clear and re-enter the trusted server first.

### Check what is really stored

While signed in as an administrator, open this read-only page:

```
https://<UOS_HOST>:11443/proxy/network/api/s/default/rest/networkconf
```

`default` is the site name. For each network check:

- `dhcpguard_enabled` is `true`
- `dhcpd_ip_1` is the router's address in that VLAN

This is an internal API and may change between versions. The page can contain private
settings, so do not share its content.

## 4. Assign a switch port

1. Open the switch, then **Port Manager**, then the port. Clear the **In Use** filter to
   see empty ports.
2. **Native VLAN / Network**: the client's network.
3. **Tagged VLAN Management**: **Block All** for a normal client port. The default,
   **Allow All**, lets a device on that port tag itself into other VLANs.
4. Select **Apply Changes**.

Keep **Allow All** on uplinks and on ports for access points that carry several VLANs.
Ports left on Default put devices in the management network.

## 5. Test

Turn off WiFi on a laptop and plug it into the port.

| Check | Expected |
|---|---|
| `ipconfig /all` | Address in the right VLAN, with the router as gateway and DHCP server |
| `ping` the gateway | Replies, if the router allows it |
| `ping` an Internet name | Replies |
| `ping` a management address | Fails, if VLANs are isolated |

| Problem | Look at |
|---|---|
| `169.254.x.x` address | Trusted DHCP server, VLAN on the trunk, DHCP on the router |
| Management address | Port still on Default |
