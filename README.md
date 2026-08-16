# RCW Linux Challenge 3 — Unauthorised Access Review

A browser-based Linux security investigation from **RCW IT Training**. Learners review an unapproved SSH session on `prod-app-02`, correlate authentication and privilege evidence, identify persistence, and submit a defensible incident finding.

## Scenario

Security incident `SEC-0816` reports an SSH login outside the approved maintenance window. The evidence reveals this chain:

1. A legacy ED25519 public key authenticates remotely as `deploysvc` from `203.0.113.77`.
2. The key belongs to a former vendor and its removal ticket is overdue.
3. `deploysvc` has overbroad passwordless sudo access, enabling root commands.
4. The intruder creates and enables `system-update.timer` to establish persistence.

All IP addresses used for suspicious external systems are documentation-only TEST-NET addresses.

## Learning objectives

| Objective | Points |
| --- | ---: |
| Confirm the unapproved access event and source | 20 |
| Identify the account and authentication method | 25 |
| Trace privilege escalation and persistence | 35 |
| Submit the evidence-based access finding | 20 |

Successful completion earns **100/100** and unlocks downloadable PNG and PDF certificates designating the learner a **Linux Challenge Champion**.

## Suggested investigation path

```bash
last -Fai
journalctl -u sshd
journalctl _COMM=sudo
systemctl list-timers --all
submit deploysvc used a compromised legacy SSH key and passwordless sudo to install system-update.timer persistence
```

Additional simulated commands include `lastlog`, `grep`, `cat`, `ssh-keygen`, `sudo -l`, `systemctl status`, `systemctl cat`, `stat`, `find`, `ausearch`, `id`, `getent`, `ss`, `history`, and `help`.

## Privacy and architecture

- Runs entirely in the learner's browser.
- No account, installation, network connection, or backend service is required.
- Learner names, commands, scores, and certificates remain on the local device.
- The terminal is a safe simulation and does not access a real host or shell.
- Certificate PDF generation is implemented locally using browser APIs.

## Run locally

Open `index.html` directly, or serve the folder using a static web server:

```bash
python3 -m http.server 4176 --bind 0.0.0.0
```

Then open `http://localhost:4176/`.

## Main files

- `index.html` — challenge, terminal, results, and certificate interface
- `styles.css` — responsive RCW visual design
- `app.js` — evidence simulation, command parser, scoring, and certificate downloads
- `assets/pradeep-raju.jpg` — approved instructor portrait used on the certificate

## Issuer

Certificates are issued by **RCW IT Training** and signed by **Pradeep Raju**.
