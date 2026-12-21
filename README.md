# Packet Tracer: Three Tickets Troubleshooting Lab

A small office network (1 router, 1 switch, 2 PCs, 1 server with DNS and HTTP) where I diagnose three broken scenarios the way a sysadmin would.

## My troubleshooting routine
1. ipconfig: check IP and gateway
2. Ping the gateway
3. Ping the server by IP
4. Ping the server by name
5. Check the switch/router with show commands

## Ticket 1: PC2 can't reach anything
- First failed test: [Ping to the gateway]
- Cause: wrong gateway
- Fix: set the gateway to 192.168.1.1

## Ticket 2: Intranet page won't load by name
- First failed test: [Ping by name]
- Cause: missing DNS record
- Fix: re-add intranet.office.local

## Ticket 3: PC1 offline after switch change
- First failed test: [Link light and show command]
- Cause: switch port Fa0/2 was shut down
- Fix: no shutdown on the interface

## Files
- tickets_working.pkt: the working network
- screenshots/: evidence for each ticket

## What I learned
-Always test in the same order so the first failure points to the cause
-Pinging by IP versus by name separates network problems from DNS problems
-A dark link or an "administratively down" status points straight at a switch port
