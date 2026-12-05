---
layout: post
title: "Maskinvare: serverhardware og feilsøking"
omrade: undervisning
steg: 1
aar: "1. år"
tags: [maskinvare, serverrom, feilsøking]
---
Det første studentene møter er et rack med servere som et tidligere kull har lagt igjen, uten dokumentasjon. Det er der studiet starter.

## Kartlegg, koble, overta, feilsøk
Faget følger samme rekkefølge som når du overtar et ukjent serverrom på jobb:

- **Kartlegg.** Studentene åpner serverne og finner ut hva som står der. De lager rackdiagram, inventarliste og kabelskjema, og bestemmer en navnekonvensjon.
- **Koble.** De setter opp switch, kabling og VLAN (virtuelle nettverk som deler opp det fysiske nettet), og tar kontroll over fjernstyringen av serverne.
- **Overta.** De går gjennom strøm, oppstart, BIOS/UEFI, firmware og lagring, og setter opp hardware-RAID (flere disker som sammen tåler at én feiler).
- **Feilsøk.** Til slutt kommer feilene, og de skal løses metodisk med en logg over hva som er prøvd.

## Fysisk tilgang er total tilgang
Studentene lærer at den som står foran serveren, eller kommer inn på styringsporten, kan gjøre hva som helst med den. Derfor er sikkerhet med helt fra første dag, også i et fag som handler om metall og kabler.

## Jernet lever videre
Serverne studentene åpner, er de samme som de skal drifte resten av studiet. Når racket er ryddet og dokumentert, installeres virtualiseringsplattformen på nøyaktig det samme utstyret.

Faget avsluttes med en praktisk prøve. Den består av én eller flere feil som skal finnes.
