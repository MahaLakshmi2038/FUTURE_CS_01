# Commands Used

## Nmap

### Initial Scan
nmap -sV testphp.vulnweb.com

Result:
Host appeared down because host discovery probes were blocked.

### Retry
nmap -Pn -sV testphp.vulnweb.com

### Scan 1

Command:

```bash
nmap -Pn -sV testphp.vulnweb.com
```

Purpose:
Identify open ports and detect running services.

Result:

- Host is reachable.
- Reverse DNS indicates hosting on Amazon EC2.
- All 1000 common TCP ports were filtered.
- No service versions were identified because no scanned ports responded.