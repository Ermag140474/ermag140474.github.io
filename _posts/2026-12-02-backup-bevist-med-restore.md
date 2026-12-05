---
layout: post
date: 2026-12-02 12:30:00 +0100
title: "Backup og gjenoppretting"
omrade: labben
tags: [virtualisering, backup, proxmox]
---
En backup er ikke verifisert før den er gjenopprettet. I virtualiseringsfaget setter studentene opp backup og tester gjenoppretting.

## Oppsett
Hver student setter opp Proxmox Backup Server (PBS) som en virtuell maskin i sitt eget nett, oppretter en datastore (lagringsområdet for backupene) og kobler den til Proxmox VE.

PBS tar inkrementelle backuper (bare endrede datablokker overføres) og bruker deduplisering (identiske datablokker lagres én gang). Lagringsbehovet vokser derfor langt mindre enn antall backuper.

## Drift
- **Verify** kontrollerer integriteten til backupene.
- **Prune** sletter gamle backuper etter en retention policy (regler for antall daglige, ukentlige og månedlige backuper).
- **Garbage collection** frigjør lagringsplass fra datablokker som ingen backup refererer til.

## Gjenoppretting
Studentene gjør først en file-level restore (gjenoppretting av enkeltfil), deretter full restore av en virtuell maskin, og måler tiden.

Den målte tiden er RTO (Recovery Time Objective, tid til systemet er tilbake i drift). Den vurderes sammen med RPO (Recovery Point Objective, hvor mye data man tåler å miste) og 3-2-1-regelen (tre kopier, to ulike medier, én offsite).
