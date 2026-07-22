# coredns-pod -- Interner DNS fuer nuhost6

CoreDNS als Pod fuer die Domain `outpost.nunet`.
Loest interne Hostnamen und Service-IPs auf, leitet alles
andere an oeffentliche DNS-Server weiter (8.8.8.8).

## Zonendatei

`config/zones/outpost.nunet` -- hier werden Hosts und Services eingetragen:

```
hell    IN  A   192.168.1.10
ca      IN  A   10.88.0.9
cloud   IN  A   <pod-ip>
```

Nach Aenderung: `nu restart coredns`

## Deploy auf nuhost6

```bash
nu compose --init coredns
cp docker-compose.yml .env compose.nuhost6.conf /nu/container/coredns/compose/
cp -a config/ /nu/container/coredns/compose/

nu compose --auto-apply /nu/container/coredns/compose/
nu container enable --ignore-check-network-config coredns
nu start coredns
```

## Andere Pods auf CoreDNS umstellen

In `compose.nuhost6.conf` der anderen Pods:

```ini
[network]
dns = <coredns-pod-ip>
```

step-ca DNS-Name in der Zone eintragen, dann koennen Services
`ca.outpost.nunet` statt die IP verwenden.

## Test

```bash
# Vom Host
dig @<coredns-ip> ca.outpost.nunet
dig @<coredns-ip> hell.outpost.nunet

# Forwarding (extern)
dig @<coredns-ip> google.com
```

## Corefile

```
outpost.nunet     -> Zonendatei (lokal)
.  (alles andere) -> Forward an 8.8.8.8 + Cache 5min
```
