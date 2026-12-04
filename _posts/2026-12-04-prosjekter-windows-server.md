---
layout: post
date: 2026-12-04 21:30:00 +0100
title: "Studentprosjekter i Windows Server"
omrade: studentprosjekter
tags: [windows-server]
---
Windows-faget har elleve arbeidskrav som bygger på hverandre gjennom hele semesteret. Fristene er satt slik at hver økt bygger videre på det forrige arbeidskravet.

1. **Installasjon og malserver.** Studentene lager en golden image (ferdig mal) og beviser at klonene får unik SID (sikkerhetsidentitet).
2. **Active Directory.** De setter opp et domene med to domenekontrollere og viser at replikeringen virker.
3. **DNS og DHCP.** En av domenekontrollerne rives og gjenreises, og replikeringen må bevises på nytt.
4. **Administrasjon med Group Policy.** Seks policyer testes som riktig bruker. Blant dem er skjermlås, hjemmeområde med targeting (policy som bare treffer utvalgte brukere) og blokkering av USB.
5. **Sertifikater.** Studentene bygger en egen PKI (offentlig nøkkelinfrastruktur), og rotsertifikatet rulles ut automatisk til klientene.
6. **Nettverk.** Hele nettet kartlegges i et IPAM-verktøy (IP Address Management, oversikt over adresser og subnett).
7. **Hybrid mot Azure.** Studentene regner ut subnett uten overlapp og kobler det lokale nettet til et Azure VNet med en kryptert VPN-tunnel.
8. **Hardening og sikkerhet.** De dokumenterer Microsoft Defender, oppdateringer og hvordan en oppdatering rulles tilbake.
9. **PowerShell.** Studentene automatiserer driften med egne script og lærer hvordan ExecutionPolicy virker.
10. **Remote Desktop Services.** Ansatte får tilgang til programmene sine via RDS. Studentene lærer de fem komponentene og lisensmodellen.
11. **Feilsøking og backup.** Til slutt ofres en server, og studentene gjenoppretter den fra backup, med dokumentasjon av hvordan det så ut før og etter. De må også forklare System State og bare-metal recovery (gjenoppretting til tom maskin).
