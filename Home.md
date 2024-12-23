Welcome to the RustScan wiki!
原文地址 [github.com](https://github.com/RustScan/RustScan/wiki/Things-you-may-want-to-do-with-RustScan-but-don't-understand-how)

Here are some things you may want to do with RustScan!

Multiple IP Scanning
====================

[](#multiple-ip-scanning)

You can scan multiple IPs using a comma separated list like so:

```
rustscan -a 127.0.0.1,0.0.0.0

```

Host Scanning
=============

[](#host-scanning)

RustScan can also scan hosts, like so:

```
➜ rustscan -a www.google.com, 127.0.0.1
Open 216.58.210.36:1
Open 216.58.210.36:80
Open 216.58.210.36:443
Open 127.0.0.1:53
Open 127.0.0.1:631

```

CIDR support
============

[](#cidr-support)

RustScan supports CIDR:

```
➜ rustscan -a 192.168.0.0/30

```

Hosts file as input
===================

[](#hosts-file-as-input)

The file is a new line separated list of IPs / Hosts to scan:

**hosts.txt**

```
192.168.0.1
192.168.0.2
google.com
192.168.0.0/30
127.0.0.1


```

The argument is:

```
rustscan -a 'hosts.txt'


```

Individual Port Scanning
========================

[](#individual-port-scanning)

RustScan can scan individual ports, like so:

```
➜ rustscan -a 127.0.0.1 -p 53
53

```

Multiple selected port scanning
===============================

[](#multiple-selected-port-scanning)

You can input a comma separated list of ports to scan:

```
➜ rustscan -a 127.0.0.1 -p 53,80,121,65535
53

```

Ranges of ports
===============

[](#ranges-of-ports)

To scan a range of ports:

To run:

```
➜ rustscan -a 127.0.0.1 --range 1-1000    
53,631

```

Adjusting the Nmap arguments
============================

[](#adjusting-the-nmap-arguments)

RustScan, at the moment, runs Nmap by default.

You can adjust the arguments like so:

```
rustscan -a 127.0.0.1 -- -A -sC

```

To run:

```
nmap -Pn -vvv -p $PORTS -A -sC 127.0.0.1

```

Random Port Ordering
====================

[](#random-port-ordering)

If you want to scan ports in a random order (which will help with not setting off firewalls) run RustScan like this:

```
➜ rustscan -a 127.0.0.1 --range 1-1000 --scan-order "Random"
53,631

```

👻 Basic Usage
==============

[](#-basic-usage)

*   [🎲 Installing RustScan](https://github.com/RustScan/RustScan/wiki/Installation-Guide)
*   [🚜 Basic RustScan Usage](https://github.com/RustScan/RustScan/wiki/Usage)

🥸 Advanced Usage
=================

[](#-advanced-usage)

*   [💡 Things you may want to do with RustScan but don't understand how](https://github.com/RustScan/RustScan/wiki/Things-you-may-want-to-do-with-RustScan-but-don't-understand-how)
*   [🎯 Increasing Speed / Accuracy](https://github.com/RustScan/RustScan/wiki/Increasing-Speed-&-Accuracy)
*   [🍜 Config File](https://github.com/RustScan/RustScan/wiki/Config-File)

⚒ Contributing
==============

[](#-contributing)

*   [📼 Contributing](https://github.com/RustScan/RustScan/wiki/Contributing)
*   [🕹 Contributing Tips](https://github.com/RustScan/RustScan/wiki/Contributing-Tips)
*   [⛳ Adding new Flags / Options](https://github.com/RustScan/RustScan/wiki/Adding-new-options---flags)
*   [👷 Maintainers](https://github.com/RustScan/RustScan/wiki/%F0%9F%91%B7-Maintainers)
*   [☁️ Deciding what to work on next](https://github.com/RustScan/RustScan/wiki/%E2%98%81%EF%B8%8F-Deciding-what-to-work-on-next)