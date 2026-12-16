<!-- vahidmalekk :: profile README -->

```console
vahidmalekk@sec:~$ whoami
```

```yaml
handle:   vahidmalekk
role:     Security Engineer — Detection x Offense
scope:    Threat Hunting · Detection Engineering · EASM · Red-Team Tooling
motto:    "know the attack to build the defense"
status:   building in the open
```

```console
vahidmalekk@sec:~$ cat ./about.txt
```

I work both ends of the wire. On defense: detection engineering (Sigma / Splunk /
Elastic), Linux threat hunting, and continuous attack-surface monitoring. On offense:
recon automation, bug-bounty pipelines, and evasion research against Linux auditing —
because the fastest way to write a rule that holds is to break the one you have.

```console
vahidmalekk@sec:~$ ls -la ./stack/
```

```text
blue/    sigma  splunk  wazuh  elastic-detection-rules  auditd  linux-forensics
offense/ recon-automation  fuzzing  evasion-research  bug-bounty
langs/   go  python  c  bash
```

```console
vahidmalekk@sec:~$ ./projects --pinned
```

| repo | what it does |
| :--- | :--- |
| **[OuOu-watchtower](https://github.com/vahidmalekk/OuOu-watchtower)** | Open-source EASM — continuous subdomain, DNS, port, HTTP & vuln monitoring `Go` |
| **[blkinjector](https://github.com/vahidmalekk/blkinjector)** | Raw ext2/3/4 block-device file injection; sidesteps write/unlink syscall logging `C` |
| **[bypass-Neo23x0-auditd-config](https://github.com/vahidmalekk/bypass-Neo23x0-auditd-config)** | Process creation via `execveat` to evade a hardened auditd baseline `C` |

```console
vahidmalekk@sec:~$ ./contact
```

```text
[*] handle ...... @vahidmalekk
[*] focus ....... make the defender's job cheaper and the attacker's louder
[*] exit 0
```
