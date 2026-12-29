# orbylis-tailscale

Tailscale integration for Orbylis Desktop.

- `org.orbylis.tailscale`: a session service. It exposes Tailscale on the session bus as
  `org.orbylis.Tailscale1` (state, sign-in link, peers, exit node, MagicDNS, SSH, send files), receives
  Taildrop files into `~/Downloads` with notifications, and pauses the exit node while a captive portal is
  being signed in to.
- `/usr/libexec/orbylis-tailscale`: root helper run through pkexec to enable or disable `tailscaled`.

System Settings, Files, onboarding and the panel are clients of the D-Bus API.
