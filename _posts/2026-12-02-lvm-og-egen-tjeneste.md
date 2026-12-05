---
layout: post
date: 2026-12-02 12:08:00 +0100
title: "LVM-utvidelse i drift og egne systemd-tjenester"
omrade: labben
tags: [linux, lvm, systemd]
---
`/var` på en server nærmer seg full, og driften trenger en tjeneste som logger status ved oppstart. Begge deler skal løses uten nedetid.

## LVM: utvidelse i drift
Serverne er installert med LVM (Logical Volume Manager, et abstraksjonslag mellom disk og filsystem):

- **PV** (physical volume): ny virtuell disk initialiseres med `pvcreate`.
- **VG** (volume group): disken legges til volumgruppen med `vgextend`.
- **LV** (logical volume): volumet for `/var` utvides, og filsystemet utvides online.

Før endringer tas et snapshot (øyeblikksbilde av VM-en) i Proxmox. Volumer utvides i drift, men krympes aldri online.

## systemd: service og timer
Studentene skriver et script som logger tidspunkt, uptime og diskbruk, og lager en egen service-unit (tjenestedefinisjon i systemd) som kjører ved oppstart og en timer-unit (systemds alternativ til cron) som kjører hver time. Oppstarten analyseres med `systemd-analyze blame`, og loggene leses med `journalctl`.

## Cockpit
Cockpit (webbasert administrasjonsgrensesnitt) gir driften oversikt over tjenester, logger og lagring.
