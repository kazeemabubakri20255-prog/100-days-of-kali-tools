# Kali Tool Deep Dives

Notes on how individual Kali Linux tools actually work, written against real lab targets.
Each deep dive goes past the flags and covers:

- **Origin:** why the tool exists and what came before it
- **Architecture:** how it's built and what it depends on
- **Mechanism:** what happens underneath when it runs
- **Commands:** the options that matter, with output from the lab
- **Failure modes:** what breaks, and why
- **Security lens:** the trust boundaries and assumptions the tool relies on

New tools are added as I study them. There is no fixed schedule.

## Lab

| Machine | IP | Role |
|---------|-----|------|
| Kali Linux | 192.168.56.100 | Attacker |
| Metasploitable 2 | 192.168.56.101 | Linux target |
| Windows 10 | 192.168.56.106 | Windows target |

Host-only VirtualBox network. Every target is mine and isolated from the internet.

## Tools

| Tool | Category | Notes |
|------|----------|-------|
| Nmap | Reconnaissance | [nmap/](nmap/) |

Next up: Masscan, Amass.

## Connect

- **LinkedIn:** [Kazeem Abubakri](https://www.linkedin.com/in/kazeem-abubakri-9b8209386)
- **GitHub:** [@kazeemabubakri20255-prog](https://github.com/kazeemabubakri20255-prog)

## License

MIT
