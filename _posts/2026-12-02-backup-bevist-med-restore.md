---
layout: post
date: 2026-12-02 12:30:00 +0100
title: "Backup som faktisk virker"
omrade: labben
tags: [virtualisering, backup, proxmox]
---
En backup du aldri har gjenopprettet fra, er ikke en backup. Det er bare en påstand om at du har en. I virtualiseringsfaget tester studentene den påstanden.

## Oppsettet
Hver student setter opp sin egen Proxmox Backup Server (PBS) som en virtuell maskin i sitt eget nett. På den lager de en datastore (lagringsområdet der backupene ligger) og kobler den til Proxmox-plattformen.

PBS tar inkrementelle backuper (bare det som er endret siden sist) og bruker deduplisering (like datablokker lagres bare én gang). Derfor kan man ta mange backuper uten at lagringsbehovet vokser like mye.

## Drift av backupen
- **Verify** kontrollerer at backupene faktisk kan leses og ikke er skadet.
- **Prune** sletter gamle backuper etter en retention policy (regler for hvor mange daglige, ukentlige og månedlige backuper som skal beholdes).
- **Garbage collection** frigjør plassen etter datablokker som ingen backup lenger bruker.

## Testen
Først gjør studentene en file-level restore (henter tilbake én enkelt fil fra backupen). Deretter gjenoppretter de en hel virtuell maskin, og måler hvor lang tid det tar.

Tiden de måler, er RTO (Recovery Time Objective, hvor lang tid det tar å få systemet opp igjen). Den henger sammen med RPO (Recovery Point Objective, hvor mye data man tåler å miste) og 3-2-1-regelen (tre kopier, to ulike medier, én utenfor huset). Det er disse tallene sjefen spør etter når noe har gått galt.
