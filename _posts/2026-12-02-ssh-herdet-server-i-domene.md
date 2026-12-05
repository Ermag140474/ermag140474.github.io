---
layout: post
date: 2026-12-02 12:20:00 +0100
title: "Logganalyse og SSH-herding med fail2ban"
omrade: sikkerhet
tags: [linux, ssh, fail2ban]
---
I Linux-faget analyserer studentene først en logg fra et brute force-angrep (systematisk gjetting av passord) mot SSH på root-kontoen. Loggen er laget for undervisningen og viser et typisk angrepsmønster.

## Herding
- **Nøkkelautentisering**: ED25519-nøkler erstatter passord. Passordinnlogging og root-innlogging deaktiveres i `sshd_config`.
- **fail2ban**: blokkerer IP-adresser automatisk etter gjentatte feilede innlogginger. Studentene utløser en ban selv for å verifisere konfigurasjonen.

## Domeneintegrasjon
Serveren meldes inn i Active Directory fra Windows-faget, slik at brukere og grupper administreres sentralt.

## Endringskontroll
Før hver endring tas et snapshot av VM-en, slik at en feilkonfigurasjon kan rulles tilbake.
