# Verification Guide

Run these checks in order.

## 1. Read the list

On **Router0**:

```text
R1# show access-lists
```

Expected output, with the counters rising as you test:

```text
Extended IP access list BLOCK
    10 deny tcp 192.168.1.0 0.0.0.255 host 192.168.2.100 eq www (n match(es))
    20 permit tcp 192.168.1.0 0.0.0.255 host 192.168.2.100 eq 443 (n match(es))
    30 deny tcp host 192.168.1.20 host 192.168.2.100 eq ftp (n match(es))
    40 deny icmp host 192.168.1.30 host 192.168.2.100 (n match(es))
    50 permit ip any any (n match(es))
```

## 2. Check where the list is applied

```text
R1# show ip interface gigabitethernet0/0
```

The output contains `Inbound access list is BLOCK`.

## 3. Test each PC

| Test | PC0 | PC1 | PC2 |
|---|:---:|:---:|:---:|
| Web browser, `http://192.168.2.100` | blocked | blocked | blocked |
| Web browser, `https://192.168.2.100` | allowed | allowed | allowed |
| `ftp 192.168.2.100` in Command Prompt | allowed | blocked | allowed |
| `ping 192.168.2.100` | allowed | allowed | blocked |

Run `show access-lists` again after the tests. The counter on each line that matched has gone up.
