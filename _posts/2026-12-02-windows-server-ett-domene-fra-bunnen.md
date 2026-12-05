---
layout: post
title: "Windows Server: Active Directory, GPO, PKI og hybrid sky"
omrade: undervisning
steg: 3
aar: "2. år"
tags: [windows-server, active-directory, azure, powershell]
---
I andre studieår bygger hver student Windows-infrastrukturen for et fiktivt selskap, fra installasjon til et domene som er sikret, automatisert og sikkerhetskopiert.

## Malserver
Windows Server 2022 installeres og generaliseres med Sysprep til en golden image (referansemal for kloning). Nye servere klones fra malen og får unik SID.

## Infrastrukturtjenester
- **Active Directory Domain Services**: domene med to domenekontrollere og replikering for redundans.
- **DNS og DHCP**: navneoppslag og adressetildeling.
- **Group Policy**: sentral konfigurasjon av brukere og maskiner, med item-level targeting (filtrering av hvem en innstilling gjelder for).
- **AD Certificate Services**: egen PKI (Public Key Infrastructure) med automatisk utrulling av rotsertifikat.
- **Hybrid mot Azure**: site-to-site VPN mellom lokalt nett og Azure VNet.

## Sikkerhet og drift
Studentene reduserer angrepsflaten med hardening, dokumenterer Microsoft Defender og oppdateringshåndtering, og automatiserer driften med PowerShell. Remote Desktop Services gir brukerne tilgang til applikasjoner.

## Gjenoppretting
Én server følger med gjennom hele semesteret. I siste økt slettes den og gjenopprettes fra backup, med dokumentasjon av tilstanden før og etter. Studentene skal også kunne forklare System State-backup og bare-metal recovery (gjenoppretting til tom maskinvare).
