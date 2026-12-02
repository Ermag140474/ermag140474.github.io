---
layout: post
date: 2026-12-02 12:20:00 +0100
title: "Angrepet i loggen, og hvordan vi stenger det"
omrade: sikkerhet
tags: [linux, ssh, fail2ban]
---
I Linux-faget får studentene først analysere en logg fra et innbruddsforsøk mot en server. Loggen er laget for undervisningen, men angrepet er typisk: Angriperen prøver passord etter passord mot root-kontoen over SSH.

Neste oppgave er å stenge den døren på sine egne servere:

- **SSH-nøkler** (ED25519) i stedet for passord. Innlogging med passord og som root slås av.
- **fail2ban** blokkerer automatisk adresser som prøver for mange ganger. Studentene må selv utløse en blokkering for å bevise at den virker.
- **Domene.** Linux-serveren meldes inn i Windows-domenet de bygde i Windows-faget, slik at de samme brukerne gjelder begge steder.

Før hver endring tar de et snapshot. Den som har stengt seg ute av sin egen server, glemmer ikke å gjøre det igjen.
