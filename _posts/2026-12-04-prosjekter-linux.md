---
layout: post
date: 2026-12-04 21:20:00 +0100
title: "Studentprosjekter i Linux"
omrade: studentprosjekter
tags: [linux]
---
Linux-faget har ni arbeidskrav. De seks første, om høsten, bygger grunninfrastrukturen. De tre siste, om våren, bygger videre på den. Serverne står urørt gjennom jula, akkurat som i virkeligheten.

1. **To servere i drift.** Studentene installerer Rocky Linux og Ubuntu Server med LVM og nøkkelbasert SSH.
2. **Logganalyse.** De går gjennom en logg fra et innbruddsforsøk og finner ut hva som skjedde.
3. **Brukerstruktur og programvare.** Brukere, grupper og rettigheter settes opp, og programvare installeres med begge pakkesystemene.
4. **Sikret server i domene.** SSH herdes, fail2ban settes opp, og serveren meldes inn i Windows-domenet.
5. **Utvidet disk og egen tjeneste.** Studentene utvider LVM-volumet uten nedetid og skriver sin egen systemd-tjeneste med timer.
6. **Fase 1 levert.** Grunninfrastrukturen dokumenteres og leveres som en milepæl.
7. **Webserver i produksjon.** nginx med to virtual hosts, TLS og brannmur i flere lag. Resultatet bekreftes med nmap.
8. **Første playbook.** Driften automatiseres med Ansible og bevises idempotent.
9. **AI-driftsassistent med MCP.** En lokal språkmodell får tilgang til serverne gjennom en MCP-server studentene programmerer selv. Grensene testes, og studentene skriver en risikovurdering.
