### GRE tunnel
```
ip tunnel add mytun mode gre local 1.2.3.4 remote 1.2.3.5
ip link set mytun up
```
http://lartc.org/howto/lartc.tunnel.gre.html

### GRE tunnel and iptables NAT/masquerade
Load the appropriate conntrack module:
`modprobe nf_conntrack_proto_gre`

### Open SSH tunnel to remote host
```
A# ssh -w any root@1.2.3.4
A# ip link set tun0 up
A# ip a add 10.0.0.1/8 dev tun0

B# ip link set tun0 up
B# ip a add 10.0.0.2/8 dev tun0
```

Creates tunX interfaces (with first available numbers) on both client and server.
Server has to be configured to allow tunelling:
`PermitTunnel yes`
And the target account has to have permissions to create tun devices.

### IP forward
`echo 1 > /proc/sys/net/ipv4/ip_forward`

### Masquerade
`iptables -t nat -A POSTROUTING -o tun0 -j MASQUERADE`

### Run command in another net namespace
`ip netns exec myns bash`