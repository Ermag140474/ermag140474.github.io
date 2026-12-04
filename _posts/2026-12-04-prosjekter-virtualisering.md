---
layout: post
date: 2026-12-04 21:40:00 +0100
title: "Studentprosjekter i virtualisering"
omrade: studentprosjekter
tags: [virtualisering]
---
I virtualiseringsfaget gjør studentene serverne fra maskinvarefaget om til en plattform. De tre første leveransene er gruppearbeid. De to siste er individuelle, fordi hver student da har sitt eget nett og sin egen brannmur.

1. **Proxmox og lagring.** Studentene installerer Proxmox VE på jernet og setter opp lagring med ZFS. RAID-nivået må begrunnes.
2. **Nettverk og den første maskinen.** De lager virtuelle nettverk med bridge og VLAN, og setter opp den første virtuelle maskinen.
3. **Brannmur, segmentering og isolasjon.** Med pfSense deles plattformen opp i soner som ikke ser hverandre.
4. **Eget nett og tilgangsstyring.** Hver student får sitt eget SDN-nett (Software Defined Networking, nettverk som defineres i programvare), sin egen pfSense og et eget område med rollebasert tilgang.
5. **Backup og samlet gjennomgang.** Studentene setter opp sin egen Proxmox Backup Server, gjenoppretter en fil og en hel maskin, og leverer en samlet gjennomgang av plattformen.
