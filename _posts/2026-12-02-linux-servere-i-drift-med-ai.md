---
layout: post
title: "Linux: serverdrift, automatisering og AI"
omrade: undervisning
steg: 4
aar: "2. år"
tags: [linux, ansible, nginx, ai]
---
I andre studieår drifter studentene Linux-servere på sin egen virtualiseringsplattform. Infrastrukturen fra høstsemesteret videreføres i vårsemesteret.

## Distribusjoner
Studentene drifter både Rocky Linux (RHEL-basert, `dnf`) og Ubuntu Server (Debian-basert, `apt`). Det gir erfaring med begge de dominerende pakkesystemene.

## Grunninfrastruktur
- **Brukere og rettigheter**: brukere, grupper og filrettigheter.
- **Herding**: nøkkelbasert SSH og fail2ban.
- **Domeneintegrasjon**: Linux-serverne meldes inn i Active Directory fra Windows-faget.
- **Tjenester og lagring**: systemd, journald og LVM (Logical Volume Manager, fleksibel volumhåndtering).
- **Webserver**: nginx med TLS og brannmur i flere lag.

## Automatisering
Studentene skriver Ansible-playbooks (deklarativ konfigurasjon av mange servere) og bruker dem til å rulle ut Zabbix-overvåking.

## AI i drift
En lokal LLM kjøres med Ollama og kobles til serverne gjennom en MCP-server (Model Context Protocol). Modellen får kun tilgang til nødvendige verktøy, etter prinsippet om minste privilegium.
