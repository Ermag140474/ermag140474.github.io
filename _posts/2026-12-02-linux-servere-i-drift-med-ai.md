---
layout: post
title: "Linux: servere i drift – med en AI-assistent"
omrade: undervisning
steg: 4
aar: "2. år"
tags: [linux, ansible, nginx, ai]
---
I andre studieår fyller studentene sin egen virtualiseringsplattform med Linux-servere. Det de bygger om høsten, drifter de videre om våren.

## To distribusjoner
Studentene jobber med både Rocky Linux og Ubuntu Server. Den første er vanlig i bedrifter, den andre i sky og DevOps. Det betyr to pakkesystemer og to måter å gjøre ting på, akkurat som i arbeidslivet.

## Fra kommandolinje til produksjon
- **Kommandolinjen**, med brukere, grupper og rettigheter.
- **Sikring.** SSH herdes, og serverne beskyttes mot innbruddsforsøk.
- **Domene.** Linux-serverne meldes inn i Windows-domenet som studentene bygde i Windows-faget.
- **Tjenester, logger og disk**, med systemd og LVM (fleksibel diskhåndtering).
- **Webserveren går live**, med nginx, TLS-sertifikater og brannmur i to lag.

## Automatisering
Studentene skriver Ansible-playbooks (oppskrifter som konfigurerer mange servere likt) og bruker dem til å sette opp overvåking. En jobb som tar en time for hånd, tar sekunder når den er automatisert.

## AI i driften
Til slutt setter studentene opp en lokal språkmodell med Ollama, og kobler den til serverne gjennom MCP (Model Context Protocol, en standard for å gi en AI tilgang til verktøy). AI-en får bare de verktøyene den trenger. Prinsippet om minste privilegium gjelder for AI-agenter på samme måte som for mennesker.
