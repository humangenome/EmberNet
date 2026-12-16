# Security Policy

## Reporting a vulnerability

If you have found a security issue in EmberNet (the app, the server, or the mod either one loads), please **do not** open a public GitHub issue.

Report it privately through GitHub's security advisory form:

- App and hub: https://github.com/HumanGenome/EmberNet/security/advisories/new
- Server: https://github.com/HumanGenome/EmberNetServer/security/advisories/new

**There is no security mailing address.** The advisory forms above are the only reporting channel; an email address claiming to be ours is not one.

Include:

- A description of the vulnerability
- Steps to reproduce
- Affected component (server / app / mod)
- EmberNet version, shown at the bottom right of the app
- Whether the issue is currently being exploited

Reports are acknowledged within 72 hours and triaged within 7 days.

## Scope

In scope:

- Remote code execution or unauthenticated takeover of an EmberNet server process
- A connected player being able to read or write arbitrary files on the host
- Authentication or admission bypass that lets an unauthorized client join, impersonate another player, or act as the server
- Privilege escalation through a mod EmberNet loads, or through the app's update path
- Tampering with the app's auto-update channel (unsigned or substituted payloads)
- Injection through a server's answer to the app, or through an `embernet://` link

Out of scope:

- Vulnerabilities in the machine your server runs on: those belong to whoever operates it
- Vulnerabilities in Emberville itself: report those to the game's developer
- Vulnerabilities in third-party mods running alongside EmberNet
- Cheating and anti-cheat concerns; EmberNet does not provide anti-cheat
- Denial of service by simply sending a server more traffic than its link can carry
- Anything requiring administrative access to the server host, which already implies full control

## Supported versions

Only the latest released version receives security fixes. EmberNet is pre-1.0 and moves fast; there is no long-term support branch.
