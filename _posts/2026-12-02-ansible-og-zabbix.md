---
layout: post
date: 2026-12-02 12:04:00 +0100
title: "Konfigurasjonsstyring med Ansible og overvåking med Zabbix"
omrade: labben
tags: [linux, ansible, zabbix, automatisering]
---
Selskapet skal ansette flere folk. Å opprette brukere og installere programvare manuelt på hver server tar tid og gir feil. Studentene går derfor fra manuell drift til Infrastructure as Code (infrastruktur beskrevet som kode).

## Ansible
- **Control node** (styremaskinen) kjører Ansible og når **managed nodes** (serverne som styres) over SSH med nøkler.
- **Inventory** (en liste over serverne, gruppert etter rolle).
- **Playbook** i YAML, med moduler som `package`, `user`, `copy` og `service`. Den installerer pakker, oppretter brukere, legger ut filer og sørger for at tjenester kjører.

Studentene kjører playbooken først med `--check` (en tørrkjøring som viser hva som ville blitt endret), og deretter for fullt. Andre kjøring skal gi `changed=0`. Det er idempotens (samme resultat uansett hvor mange ganger du kjører). Passord krypteres med Ansible Vault.

## Overvåking med Zabbix
Studentene setter opp en Zabbix-server (overvåkingsplattform med database og webgrensesnitt) på en egen virtuell maskin. Den første agenten installeres manuelt, slik at de forstår hva som skjer. Resten rulles ut med Ansible.

Agentene bruker aktive sjekker (agenten sender data selv) og host metadata (informasjon om operativsystem og rolle). Med autoregistrering legges nye servere inn automatisk og får riktig template (ferdig pakke med målepunkter, triggere og grafer).

## Alarm
Til slutt lager studentene en trigger som går når noen endrer brukerlisten på en server. Overvåking handler ikke bare om disk og minne, men også om å oppdage endringer som ikke skulle skjedd.
