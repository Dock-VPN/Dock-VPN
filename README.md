# DockVPN (in active development)

<p align="center">
  <img src="https://dockvpn.com/images/dock_banner_image.webp" alt="DockVPN banner" width="900" />
</p>

<p align="center">
  <img src="https://dockvpn.com/images/dock_vpn_hero.webp" alt="DockVPN device" width="520" />
</p>

## Project status (security hold)

This repository is **intentionally kept hidden / in-development** while **security audits** are performed across the codebase.

- **Do not treat this as production-ready**
- **APIs, install flows, and defaults may change without notice**

DockVPN is **based on [NetBird](https://netbird.io/)** (WireGuard®-based mesh networking) and adds the “home VPN” experience on top.

---

## What DockVPN is (in plain English)

DockVPN is a **home VPN**: instead of sending your traffic through a random shared VPN server, it routes your internet traffic **through your own home network** (via a small device or Linux machine you control).

That means:

- **Websites see your normal “home” internet** (more consistent identity, fewer suspicious logins)
- **Public Wi‑Fi becomes safer** (your traffic is encrypted back to your home)
- **Your devices behave like they’re at home** (smart home access, local services, etc.)

<p align="center">
  <img src="https://dockvpn.com/images/cafe_no_bg.webp" alt="Cafe" width="180" />
  <img src="https://dockvpn.com/images/dock_vpn_hero_w400.webp" alt="Dock" width="180" />
  <img src="https://dockvpn.com/images/simpsons_no_bg_4k.webp" alt="Your house" width="180" />
</p>

---

## How it works (general flow)

DockVPN is built around three roles:

- **Client device(s)**: your phone/laptop/TV when you’re away
- **Server (VPS)**: the always-online coordinator that helps devices find each other and connect securely
- **DockVPN device (or any Linux machine at home)**: your “exit node” that sends traffic out to the internet from your home

High-level traffic flow:

```text
Your phone/laptop (client)
   |
   | Encrypted tunnel (WireGuard via NetBird)
   v
DockVPN device at home (exit node)
   |
   | Normal home internet
   v
Websites / apps
```

In other words: **you connect once**, and then **your internet “exits” from home**, so your device acts like it never left.

---

## Fully self-hosted: what you need

To run DockVPN fully self-hosted you’ll typically need **three things**:

1. **Client device(s)**  
   - The devices you want to “bring home” (phone, laptop, etc.)

2. **A VPS (server)**  
   - A small cloud server with a public IP + domain (the coordination/control plane)

3. **A DockVPN device (or other Linux machine) at home**  
   - Raspberry Pi or any always-on Linux box on your home network
   - Acts as the **exit node** (where your traffic leaves to the public internet)

If you can picture it as a chain:

```text
Client(s)  ⇄  VPS coordination  ⇄  Home exit node  ⇄  Internet (as your home)
```

---

## Why this isn’t a “typical VPN”

Typical consumer VPNs often:

- Route through **shared servers you don’t control**
- Use IPs that are **shared by thousands of users**
- Get **blocked or flagged** more often

DockVPN aims for:

- **Your own gateway**
- A more **consistent identity**
- **Your network, your control**

---

## Repository layout (at a glance)

If you’re exploring the code:

```text
server/          VPS install + backend services
dockvpn_device/  Home “exit node” agent + installer
client/          Client apps / installers
```

For detailed setup steps, see `SETUP_GUIDE.md`.

---

## Notes

- **Security review in progress**: this repo is being developed with audits underway; expect changes.
- **NetBird foundation**: DockVPN builds on NetBird’s WireGuard®-based mesh to keep the networking layer robust.

