# Cisco ASA Virtual Tunnel Interfaces (VTI)

Route-Based VPN is available on Cisco ASA devices with the VTI feature in recent software versions. 

## DHCP Relay Failover Bug

DHCP Relay configuration on Cisco ASA has traditionally required specifying the outbound interface name over which the Relay Server is reached.
There is a DHCP Relay configuration syntax which appears to use the routing table dynamically to locate the relay server, however it appears to be implemented under the hood with interface name.
* When the DHCP Relay Server reachability changes routing paths with interface-agnostic configuration.
  * The DHCP Relay Enablement commands magically disappear from the running configuration
  * The DHCP Relay Server would be reachable over an alternative routing path, but the missing commands result in DHCP Relay disablement/failure.
* As a workaround, users can configure Embedded Event Manager recurring job to re-apply the DHCP Relay Enablement commands.
  * This can be done on an interval based on the needs of your deployment, something like 15-minute interval might work.
* This bug has been seen using Virtual Tunnel Interfaces (VTI) primary and alternate to reach the DHCP Relay Server
  * When the best route primary VTI goes down, the bug is triggered. Routing fails over to the alternate secondary VTI, but DHCP Relay ends up disabled due to the bug.
* ASA v9.14.1+ added a feature for statically configuring [DHCP Relay Server outbound over a VTI tunnel][asa-new-feat], but sadly that provides No failover option if that VTI goes down.
  * For failover, the interface-agnostic configuration syntax for DHCP Relay must be used.
* An alternative would be to use a Loopback interface as the Source for DHCP Relay traffic, but sadly the loopback is not configurable as a DHCP Relay source interface.
  * This would be a good thing to request as a feature enhancement - dhcp relay configured via the loopback interface.
* Another related bug, the ASDM GUI appears to have options for interface-agnostic dhcp relay config - but this appears to be broken in the latest releases.
  * Workaround is to use the command line to configure interface-agnostic DHCP Relay, but the above bug limits the usefulness of this configuration style.

## Policy Based Traffic Selectors

The older Crypto Map IPsec configuration style was used to specify Policy-Based Traffic Selectors.
With the new VTI configurations, the ability to specify traffic selectors was missing until v9.19.1.
Now that the feature has been added, VTI tunnels should be able to fully replace crypto map configs.
One difference still being that VTI tunnels require some form of routing either static or dynamic.
Routing for crypto map tunnels was accomplished using the route entries associated with the underlying interface.
All legacy crypto map tunnels associated with the same outbound interface shared the same route table entries.

* *["9.19(1) [Added] Support for configuring specific traffic selectors using ACL for a static VTI."][6]*
  * `tunnel protection ipsec policy ACL_NAME`
  * *"The `tunnel protection ipsec policy` command is an optional command. If an ACL isn’t attached to a static VTI, by default any-any traffic selector is chosen for the VTI tunnel."*
* *"The [access list can contain single or multiple list selectors][4]. If you do not configure this command, the static VTI interface proposes any-any selectors, which is the default behavior."*
* The similar feature for Palo Alto firewalls is called "Proxy ID's"
  * All IPsec tunnels on Palo Alto are route-based VTI style.
  * Palo Alto allows static route entries based on interface name which is nice for tunnel interfaces.
    * ASA does not seem to support routing based solely on next-hop interface name.

## TCP MSS Bug

There is a Cisco Bug for the `sysopt connection tcpmss ...` TCP MSS Clamping feature which requires the setting to be reapplied
EVEN when the setting is listed correctly in the running and startup configuration! See my ASA TCP MSS notes for details.
* One of the triggers of the bug is configuration (new or changes) of VTI Tunnel Interfaces.
* Remove and reapply the `sysopt connection tcpmss ...` setting to work around the bug.

## VTI IPv6 Support

In [ASA version 9.16, support for static-routed IPv6 was added to the VTI feature][asa916rn] set.

In [ASA version 9.19, support for IPv6 BGP was added to the VTI feature][4] set.

New features are also listed on [the ASA New Features][asa-new-feat] documentation page.

It sounds like a single VTI can use only one of either IPv4 or IPv6 for transport (source/dest for IPsec), and only one of either IPv4 or IPv6 for tunnel-data (tunnel mode).
In order to support both IPv4 and IPv6 between two nodes, it appears that two VTI's would need to be created?
Good news is that the maximum number of VTI interfaces was increased when IPv6 tunnel mode was added.

## Dynamic VPN with BGP

In combination with eBGP routing, a dynamic VPN can be created.

Beware that asynchronous routing can be introduced by BGP due to multiple equal-length AS Paths for a destination prefix.

To avoid asynchronous routing, I recommend suppressing "backup" paths using AS-Path Prepending (with route-map on neighbor config line).

## Diffie Hellman Groups

Some notes or links for Cisco ASA Diffie Hellman Groups.

* Cisco Community - Security Knowledge Base - [ASA Diffie Hellman Groups][5]

## IPsec VPN License Usage

Use command `show vpn-sessiondb license-summary` to view current and historical peak license count usage against the entitled maximum on the device.

[asa916rn]: https://www.cisco.com/c/en/us/td/docs/security/asa/asa916/release/notes/asarn916.html
[asa918vpn-vti]: https://www.cisco.com/c/en/us/td/docs/security/asa/asa918/configuration/vpn/asa-918-vpn-config/vpn-vti.html
[asa-new-feat]: https://www.cisco.com/c/en/us/td/docs/security/asa/roadmap/asa_new_features.html
[4]: https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/vpn/asa-924-vpn-config/vpn-vti.html
[5]: https://community.cisco.com/t5/security-knowledge-base/diffie-hellman-groups/ta-p/3147010
[6]: https://www.cisco.com/c/en/us/td/docs/security/asa/asa-cli-reference/T-Z/asa-command-ref-T-Z/m_tl-tz.html
