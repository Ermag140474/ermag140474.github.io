---
layout: post
title: "Virtualisering: fra jern til plattform"
omrade: undervisning
steg: 2
aar: "1. og 2. år"
tags: [virtualisering, proxmox, pfsense, backup]
---
Når serverne i racket er kartlagt og ryddet, gjør studentene dem om til en plattform som kan kjøre mange servere samtidig.

## Ekte maskinvare, ikke simulert
Studentene installerer Proxmox VE (en virtualiseringsplattform som kjører virtuelle maskiner og containere) rett på serverne fra maskinvarefaget. Lagringen settes opp med ZFS (et filsystem som oppdager og retter datafeil). RAID-nivået må begrunnes, fordi det ikke kan endres etterpå.

## Nettverk og brannmur
Plattformen deles opp i soner med virtuelle nettverk og VLAN. Mellom sonene står en pfSense-brannmur (en egen virtuell ruter og brannmur). Hver avdeling i det fiktive selskapet får sitt isolerte nett, og hver bruker får bare de rettighetene de trenger.

## Backup som er bevist
Studentene setter opp en egen backupserver og lager en backup-strategi. Så tester de den: Plattformen må kunne gjenopprettes fra backup før den regnes som ferdig.

## Grunnmuren for resten
Faget går over to semestre. Det studentene bygger om våren, tar de opp igjen og bygger videre på om høsten, slik det fungerer når man overtar et driftsmiljø. Plattformen de leverer, er den samme som Windows- og Linux-serverne skal kjøre på senere.
