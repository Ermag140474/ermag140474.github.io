---
layout: post
title: "Virtualisering: Proxmox, SDN og backup"
omrade: undervisning
steg: 2
aar: "1. og 2. år"
tags: [virtualisering, proxmox, pfsense, backup]
---
Når maskinvaren er kartlagt, bygges den om til en virtualiseringsplattform.

## Hypervisor og lagring
Studentene installerer Proxmox VE (type 1-hypervisor for virtuelle maskiner og containere) direkte på serverne fra maskinvarefaget. Lagringen settes opp med ZFS (filsystem og volumhåndtering med innebygd integritetskontroll). Valg av RAID-nivå må begrunnes, siden det ikke kan endres etter opprettelse.

## Nettverk og segmentering
Plattformen segmenteres med Linux bridges, VLAN og SDN (Software Defined Networking). En pfSense-brannmur (virtuell ruter og brannmur) styrer trafikken mellom sonene. Tilgang styres med RBAC (rollebasert tilgangskontroll).

## Backup
Studentene setter opp Proxmox Backup Server, definerer en backup-strategi og verifiserer den med gjenoppretting.

## Kontinuitet
Faget går over to semestre, og plattformen videreføres mellom dem. Windows- og Linux-serverne i de neste fagene kjører på denne plattformen.
