---
layout: post
date: 2026-12-02 12:08:00 +0100
title: "LVM-utvidelse i drift og egne systemd-tjenester"
omrade: labben
tags: [linux, lvm, systemd]
---
En server er i ferd med å gå tom for plass på `/var`, og driftsvakta vil ha en tjeneste som logger status ved hver oppstart. Begge deler skal fikses uten nedetid.

## LVM: mer plass i drift
Serverne er satt opp med LVM (Logical Volume Manager, et lag mellom diskene og filsystemet) helt fra installasjonen. Nå får studentene bruk for det:

- **PV** (physical volume): den nye virtuelle disken gjøres klar for LVM.
- **VG** (volume group): disken legges til i volumgruppen, som da får mer ledig plass.
- **LV** (logical volume): volumet som `/var` ligger på, utvides, og filsystemet vokser med mens serveren kjører.

Før de rører lagringen, tar de et snapshot (et øyeblikksbilde av maskinen) i Proxmox. Regelen er å utvide volumer i drift, men aldri krympe dem.

## systemd: egen tjeneste og timer
Studentene skriver et script som logger dato, uptime og diskbruk. Så lager de en egen systemd-unit (en konfigurasjonsfil som beskriver en tjeneste) som kjører scriptet ved oppstart, og en timer-unit (systemds svar på cron) som kjører det hver time. Etter en omstart analyserer de oppstarten med `systemd-analyze blame` og leser loggen med `journalctl`.

## Cockpit
Til slutt får driftsvakta Cockpit (et webgrensesnitt for Linux-administrasjon), der de kan se tjenester, logger og disk i nettleseren.
