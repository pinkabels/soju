# Setting up per-user IP addresses

If your bouncer hosts many users, you may want to assign a unique IP address for
each user. This allows upstream networks to easily ban a single user when a
misbehavior is detected, instead of banning the whole bouncer.

Assuming you're running Linux and want to use the IPv6 prefix `2001:db8::/32`:

1. Setup the router to redirect ingress packets with one of these IP addresses
   as the destination to your bouncer.
2. Enable `net.ipv6.ip_nonlocal_bind=1` with `sysctl`.
3. Setup a local route for this prefix:
   `ip route add local 2001:db8::/32 dev lo`
4. Check network connectivity:
   `curl -6 --interface 2001:db8::42 https://emersion.fr`
5. Configure soju to use this IP range: `upstream-user-ip 2001:db8::/32`

The address `2001:db8::1` will be left unused. Users will be assigned IP
addresses starting from `2001:db8::2`.

The IRC `/whois` command can be used to double-check that the expected IPv6
addresses are being used.

## Manually assigning bind IP addresses

This method provides explicit per-user bind IP assignment instead of
automatic address allocation via `upstream-user-ip`.

This is useful when the host already has multiple IP addresses configured
(for example, manually assigned IPv6 addresses, additional addresses from a
provider, or addresses routed via a tunnel broker) and each user should use
a predetermined source address.

Unlike `upstream-user-ip`, soju will not allocate addresses automatically.
The specified address must already be configured as a local address on the host
for outbound connections.

Administrators can manage a user's bind IP with BouncerServ:

```
user update <username> -bindhost <ip>
user update <username> -clear-bindhost
```

or from the command line:

```
sojudb set-bindhost <username> <ip>
sojudb clear-bindhost <username>
```

Changes to a user's bind IP only affect new upstream connections. Existing
connections will continue using their current source address until they
reconnect.

When no bind IP is configured, soju uses the operating system's default
source address selection.
