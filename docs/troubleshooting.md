# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| Every test is allowed | List is not applied | `show ip interface gigabitethernet0/0` says `Inbound access list is BLOCK` |
| https is blocked too | Line 20 is below a broader deny | `show access-lists` shows line 20 `permit tcp ... eq 443` |
| PC1 can still use FTP | Line 30 has a wrong address | `show access-lists` shows `deny tcp host 192.168.1.20 ... eq ftp` |
| PC2 can still ping | Line 40 has a wrong address | `show access-lists` shows `deny icmp host 192.168.1.30 ...` |
| Nothing works for any PC | The `permit ip any any` line is not in the list | `show access-lists` shows line 50 |
| A service does not answer even when allowed | Service is off on Server0 | Server0 **Services** tab has HTTP, HTTPS and FTP turned on |
| Counters stay at zero | No traffic has crossed the list | Run a test again, then `show access-lists` |
