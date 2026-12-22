# Network and DNS

## Interfaces, addresses, routes

```bash
ip -br a                    # interfaces and addresses
ip -s link                  # RX/TX errors, drops, overruns
ip r                        # routing table (default via ...)
ip route get 1.1.1.1        # which route/source is used
ethtool <iface>             # link speed/duplex if available
```

- Errors/drops increasing on an interface: bad NIC/driver, MTU mismatch, ring buffer overflow, or cloud network limits.
- Missing default route or wrong source IP breaks egress; policy routing can make `ip r` look fine while a specific destination fails (`ip route get <dst>`).

## Sockets and ports

```bash
ss -tulpn                   # listening TCP/UDP sockets with process
ss -tanp state established  # established connections
ss -s                       # summary
ss -ltnp 'sport = :8080'    # who listens on a port
lsof -i :8080
fuser 8080/tcp
```

- `ss` replaces netstat; `-p` needs root to see other users' processes.
- Many `TIME-WAIT`/`CLOSE-WAIT` connections: connection churn, app not closing sockets, or ephemeral port exhaustion (`ss -s`, `cat /proc/sys/net/ipv4/ip_local_port_range`).

## Connectivity tests

```bash
ping -c 4 <host>
traceroute <host>  |  mtr -rwzbc 10 <host>     # path and loss per hop
nc -vz <host> <port>                            # TCP connect test
curl -v --connect-timeout 5 https://<host>/healthz
curl -sS -o /dev/null -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first=%{time_starttransfer} total=%{time_total}\n' https://<host>/
```

- `ping` may be blocked by ICMP/firewalls while TCP works — don't treat ping failure alone as proof of outage.
- Distinguish: DNS failure, TCP connect failure (firewall/security group/port), TLS handshake failure, HTTP error. `curl -v` shows each phase.
- Slow `time_namelookup` → DNS; slow `time_connect` → network/firewall; slow `time_appconnect` → TLS; slow `time_starttransfer` → server processing.

## DNS

```bash
cat /etc/resolv.conf
getent hosts app.example.com         # uses NSS (what apps actually see)
dig +short app.example.com           # direct DNS query
dig +short @10.0.0.2 app.example.com # query a specific resolver
resolvectl status                    # systemd-resolved if in use
nslookup app.example.com
cat /etc/nsswitch.conf               # hosts/files/dns order
```

- Check search domains and `ndots`; short names may be tried against multiple search domains before the real one (slow lookups).
- Negative answers/TTL caching: a recently changed DNS record may be cached (`dig` shows TTL); test against the authoritative server (`dig NS`, then `@ns`).
- In Kubernetes, check CoreDNS pods and `ndots:5`; use FQDNs with trailing dot for external names if lookups are slow.
- Verify `/etc/hosts` overrides and split-horizon DNS (internal vs external resolvers).
- UDP 53 blocked or fragmented (large DNSSEC responses) can cause intermittent failures; test TCP fallback (`dig +tcp`).

## Packet capture

```bash
tcpdump -ni any -c 100 port 443
tcpdump -ni eth0 -c 200 -w /tmp/cap.pcap 'host 10.0.0.5 and port 8080'
tcpdump -ni any -c 20 -A 'tcp port 80'
tcpdump -ni any -c 50 'icmp or icmp6'
```

- Use `-c` limits and filters; captures can contain PII/credentials — store securely and delete when done.
- `-w` with `-C`/`-W` rotation prevents filling disks.
- To inspect TLS/HTTP contents, use `curl -v`/application logs or terminate TLS; tcpdump only shows metadata unless keys are available.

## Firewall, NAT, and connection tracking

```bash
iptables -S 2>/dev/null | head -50
nft list ruleset 2>/dev/null | head -80
ufw status verbose 2>/dev/null
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max
conntrack -S 2>/dev/null       # insert_failed, drop, etc. if conntrack-tools installed
```

- Cloud security groups/NACLs also filter traffic; a host firewall can be open while the security group blocks.
- NAT gateway/instance issues cause outbound timeouts; test from the host and from the target.

## TLS and certificates

```bash
openssl s_client -connect host:443 -servername host -showcerts </dev/null
echo | openssl s_client -connect host:443 -servername host 2>/dev/null | openssl x509 -noout -dates -subject
curl -vI https://host/
```

- Check expiry, hostname (SAN), chain completeness, and whether the client trusts the CA (internal CA trust store).
- Clock skew on the client/host breaks TLS and token validation (`timedatectl`, `date -u`).

## Retransmits and MTU

```bash
nstat -az 2>/dev/null | grep -iE 'retrans|timeout|drop'
ss -tin                              # per-socket retransmit info
ping -M do -s 1472 <host>            # test 1500-byte MTU (1472 + 28 ICMP/IP)
tracepath <host>                     # path MTU discovery
```

- High retransmits + low throughput often means packet loss, congestion, or MTU blackholes (VPN/tunnel/overlay networks).
- MTU issues show up as small requests succeeding and large payloads/TLS handshakes hanging.
