---
layout: post
date: 2026-12-02 12:04:00 +0100
title: "Konfigurasjonsstyring med Ansible og overvåking med Zabbix"
omrade: labben
tags: [linux, ansible, zabbix, automatisering]
---
Manuell installasjon og brukeradministrasjon på hver server skalerer dårlig og gir avvik mellom serverne (configuration drift). Studentene går derfor fra manuell drift til Infrastructure as Code (infrastruktur beskrevet som kode).

## Ansible
- **Control node** (styremaskinen) kjører Ansible og når **managed nodes** (serverne som styres) over SSH med nøkkelautentisering. Ansible er agentløst.
- **Inventory** (liste over serverne, gruppert etter rolle).
- **Playbook** i YAML, med moduler som `package`, `user`, `copy` og `service` for pakker, brukere, filer og tjenester.

Playbooken kjøres først med `--check` (tørrkjøring som viser planlagte endringer), deretter for fullt. Andre kjøring skal gi `changed=0`, som viser at playbooken er idempotent (gir samme sluttilstand uansett antall kjøringer). Hemmeligheter krypteres med Ansible Vault.

## Overvåking med Zabbix
Studentene installerer Zabbix server (innsamling, triggere og database) og frontend (webgrensesnitt) på en egen virtuell maskin. Den første agenten installeres manuelt. Resten rulles ut med Ansible.

Agentene kjører aktive sjekker (agenten henter oppgavelisten og sender data selv) og sender host metadata (operativsystem og rolle). Autoregistrering legger nye verter inn automatisk og kobler på riktig template (sett med items, triggere og grafer).

## Sikkerhetsalarm
Studentene lager en trigger som utløses ved endring i brukerlisten på en server. Overvåkingen dekker dermed både ytelse og integritet.
