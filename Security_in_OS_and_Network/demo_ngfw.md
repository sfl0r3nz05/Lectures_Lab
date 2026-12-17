# Demo 5 – Next-Generation Firewall: pfSense + Suricata

Goal: show how a stateful firewall (pfSense/pf) gains IDS/IPS capabilities with Suricata, using the ET Open ruleset and a custom signature.

## Lab topology (VMware)

```
Internet ── VMnet8 (NAT) ── em0 WAN  [ pfSense + Suricata ]  em1 LAN ── VMnet1 (host-only) ── Ubuntu client
                            DHCP                               192.168.65.10/24            192.168.65.100 (DHCP)
```

- Web GUI: `https://192.168.65.10` (self-signed certificate warning is expected)
- The client **must** use pfSense as its gateway; traffic from the host does not cross the firewall.

## 0. Pre-checks

| Where | Check |
|---|---|
| Client | `ip route` → `default via 192.168.65.10` |
| Client | `curl -I http://neverssl.com` → `HTTP/1.1 200 OK` |
| pfSense → System → Advanced → Networking | Checksum, TSO and LRO offloading **disabled** (reboot after changing) |
| pfSense → Diagnostics → Command Prompt | `ifconfig em1 \| grep options` → no `TXCSUM`, `RXCSUM`, `TSO4`, `LRO` |
| Services → Suricata → Interfaces | LAN instance running (green) |

## 1. Stateful firewall (pf)

1. Dashboard → **State table size** → *Show states* (or Diagnostics → States).
2. From the client: `curl http://neverssl.com/`
3. Filter states by `192.168.65.100`: the connection appears in the state table (same idea as `conntrack` in iptables).

## 2. Suricata setup (already done before class)

1. System → Package Manager → install `suricata`.
2. Suricata → Global Settings → enable **ETOpen** → Updates → **Update**.
3. Interfaces → Add → **LAN** → LAN Categories: *Resolve Flowbits*, `emerging-scan`, `emerging-policy`, `emerging-attack_response`.
4. LAN Rules → Category `custom.rules`:

```
drop http $HOME_NET any -> any any (msg:"UNIR LAB - blocked test URL"; http.uri; content:"unir-test"; classtype:web-application-attack; sid:1000001; rev:2;)
```

## 3. IDS mode – detect only

LAN Settings: **Block Offenders unchecked**. Restart the instance.

```bash
# ET Open signature: fake Nmap scanner user-agent
curl -A "Mozilla/5.0 (compatible; Nmap Scripting Engine; https://nmap.org/book/nse.html)" http://neverssl.com/

# Custom signature
curl -m 10 http://neverssl.com/unir-test
```

Suricata → **Alerts** (instance LAN):

| SID | Expected alert | Action |
|---|---|---|
| 1:2024364 | ET SCAN Possible Nmap User-Agent Observed | ⚠ alert |
| 1:1000001 | UNIR LAB - blocked test URL | ⚠ alert (page still downloads) |

Discussion: in IDS mode a `drop` rule only alerts; the sensor is not in the traffic path.

## 4. IPS mode – block inline

LAN Settings: **Block Offenders ✔** → **IPS Mode: Inline Mode** → Save → restart the instance.

```bash
curl -m 10 http://neverssl.com/            # allowed
curl -m 10 http://neverssl.com/unir-test   # dropped → curl: (28) Operation timed out
```

Alerts: 1:1000001 now shows the **drop** action.

> If inline mode fails on the virtual NIC, use **IPS Mode: Legacy**: the offending IP is blocked through a pf table (see the **Blocks** tab). Difference: Legacy blocks *after* the first packet passes; Inline drops *that* packet.

## 5. What the NGFW cannot see

```bash
curl -m 10 -o /dev/null -w "%{http_code}\n" https://example.com/unir-test   # 404 from the server, not blocked: URL travels encrypted (TLS)
```

Only metadata (SNI, JA3/JA4) is visible without TLS decryption.

## 6. Alert tuning

- Engine alerts such as `SURICATA HTTP Response excessive header repetition` (1:2221036) are true but harmless (the server sends `Vary` twice).
- Click the red **✕** next to the SID → added to **Suppress** list.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Applayer Detect protocol only one direction`, `STREAM excessive retransmissions` | Offloading still enabled → disable and **reboot** |<s>
| `curl: Received HTTP/0.9 when not allowed` | Server issue (e.g. example.com); use `neverssl.com` |
| No alert for `uid=0(root)` | SID 2100498 is an *attack response* rule (server → client); a request with that string does not match |
| testmynids.org | Domain is parked; no longer usable as a test |
| No alerts at all | Instance stopped, wrong categories, or client not using pfSense as gateway |