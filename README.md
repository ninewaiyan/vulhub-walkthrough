# Vulhub Walkthroughs

Step-by-step learning walkthroughs for Vulhub labs — *what* to do, *why* each
step matters, and how to verify you actually got it.

> For authorized local lab use only. Every walkthrough documents scope first
> and targets a disposable Vulhub container.

## Index

| App | Vulnerability | Walkthrough |
|---|---|---|
| 1Panel | CVE-2024-39907 — authenticated SQL injection → arbitrary file write (root) | [1panel/CVE-2024-39907.md](1panel/CVE-2024-39907.md) |
| Apache ActiveMQ | CVE-2026-149118 — WebSocket subprotocol → XBean RCE (unauth, root) | [activemq/CVE-2026-149118.md](activemq/CVE-2026-149118.md) |
| Gotenberg | CVE-2026-40281 — ExifTool argument injection → unauthenticated RCE | [gotenberg/CVE-2026-40281.md](gotenberg/CVE-2026-40281.md) |
| Vite | CVE-2026-39363 — HMR WebSocket `fetchModule` arbitrary file read | [vite/CVE-2026-39363.md](vite/CVE-2026-39363.md) |
| Apache Tomcat | CVE-2026-34486 — Tribes EncryptInterceptor bypass → Java deserialization RCE | [tomcat/CVE-2026-34486.md](tomcat/CVE-2026-34486.md) |
| Apache ActiveMQ | CVE-2026-34197 — Jolokia `addNetworkConnector` → XBean Spring XML RCE | [activemq/CVE-2026-34197.md](activemq/CVE-2026-34197.md) |
| Nginx UI | CVE-2026-27944 — unauthenticated backup download + key leak → admin takeover | [nginx-ui/CVE-2026-27944.md](nginx-ui/CVE-2026-27944.md) |
| OpenClaw | CVE-2026-25253 — CSWSH token leak → config.patch CLI backend → RCE | [openclaw/CVE-2026-25253.md](openclaw/CVE-2026-25253.md) |
| GNU InetUtils | CVE-2026-24061 — telnetd `USER` argument injection → root auth bypass | [inetutils/CVE-2026-24061.md](inetutils/CVE-2026-24061.md) |
| n8n | CVE-2026-21858 + CVE-2025-68613 — unauth file read → forged admin JWT → expression RCE | [n8n/CVE-2026-21858.md](n8n/CVE-2026-21858.md) |

## How to read a walkthrough

1. Read the **Why** note under each step before running the command.
2. Run the commands against your own Vulhub lab instance.
3. Confirm the **verification** step yourself (never trust a 200/500 alone).
4. Try the challenge again from a clean container without looking.

## Lab setup example (1Panel)

```bash
cd vulhub/1panel/CVE-2024-39907
docker compose up -d
# target: http://<host>:10086
```
