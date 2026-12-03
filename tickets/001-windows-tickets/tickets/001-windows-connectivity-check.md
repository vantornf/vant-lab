# Ticket 001 — Connected to Wi-Fi, but YouTube won't load

**Environment:** Windows home lab  
**Scenario:** Simulated help desk ticket  
**Outcome:** Issue not reproduced

## Reported issue

The user reports that their PC is connected to Wi-Fi, but YouTube
won't load.

## Troubleshooting

- Ran `ipconfig` and confirmed the Wi-Fi adapter had an IPv4 address
  and a default gateway.
- Ran `nslookup youtube.com` and confirmed DNS returned an IP address.
- Ran `Test-NetConnection youtube.com -Port 443` and got
  `TcpTestSucceeded: True`.
- Opened `https://youtube.com` in the browser and confirmed the
  homepage loaded.

## Outcome and next step

YouTube loaded during testing. I made no changes. If the issue
returns, I'd ask for the exact URL and browser error, then try the
same URL in another browser to check whether the issue is specific
to the original browser.

## User update

I was able to open YouTube during testing. If it happens again,
please send me the exact link and any error message you see.
