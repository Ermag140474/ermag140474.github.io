---
layout: post
date: 2026-12-02 12:06:00 +0100
title: "nginx med virtual hosts, TLS og brannmur"
omrade: labben
tags: [linux, nginx, tls, brannmur]
---
Det fiktive selskapet skal lansere to nettsteder på samme server: et offentlig nettsted og et internt intranett. Begge skal bruke HTTPS, men bare det ene skal være synlig fra internett.

## nginx med virtual hosts
Studentene setter opp nginx med to virtual hosts (flere nettsteder på samme server, skilt på vertsnavn). Hvert nettsted har sin egen dokumentrot og sin egen tilgangslogg.

## TLS og HTTPS
De genererer et TLS-sertifikat som dekker begge vertsnavnene, og aktiverer HTTPS. All trafikk på HTTP blir sendt videre til HTTPS med en 301-omdirigering (permanent videresending). Før hver endring testes konfigurasjonen med `nginx -t`.

## Brannmur i lag
- **Hostbrannmur** (brannmuren på selve serveren): `ufw` slipper bare inn SSH, HTTP og HTTPS. Alt annet blokkeres.
- **Tilgangskontroll i nginx**: intranettet svarer bare på interne adresser.
- **NAT i pfSense**: det offentlige nettstedet får en port forward (videresending fra internett). Intranettet får ingen. Den manglende regelen er selve sikkerhetstiltaket.

## Verifisering
Studentene sjekker eksponeringen fra begge sider med nmap (portskanner) og curl, og finner igjen sin egen skanning i tilgangsloggen. Alle regler dokumenteres i en tabell over hva som er tillatt og hva som er blokkert, med en begrunnelse for hver regel.
