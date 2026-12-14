# Implementation

1. Configure four firewall interfaces.
2. Restrict management to authorized admin host.
3. Permit designated DNS and required application flows.
4. Forward WAN HTTPS to public web server.
5. Configure Squid proxy on TCP 3128 with domain filtering and 20 MB download limit.
