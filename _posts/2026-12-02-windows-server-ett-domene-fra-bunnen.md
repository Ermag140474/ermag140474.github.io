---
layout: post
title: "Windows Server: Active Directory, GPO, PKI og hybrid sky"
omrade: undervisning
steg: 3
aar: "2. år"
tags: [windows-server, active-directory, azure, powershell]
---
I andre studieår får hver student ansvaret for IT-en i et fiktivt selskap. Oppgaven er å bygge hele Windows-infrastrukturen selv, fra en tom virtuell maskin til et domene som er sikret, automatisert og tatt backup av.

## Én server blir til mange
Først installeres Windows Server 2022, og serveren gjøres om til en golden image (en ferdig mal som nye servere klones fra). Med én god mal går det på minutter å sette opp en ny server, og det er slik det gjøres i store driftsmiljøer og i skyen.

## Fra server til selskap
Deretter bygges tjenestene lag for lag, og hvert lag bygger på det forrige:

- **Active Directory** (katalogtjenesten som holder styr på brukere, maskiner og tilganger). Studentene setter opp flere domenekontrollere, slik at selskapet fortsetter å virke selv om én server faller ut.
- **DNS og DHCP**, som gir maskinene navn og adresser.
- **Group Policy** (sentral styring av innstillinger), som lar én endring treffe hundre maskiner samtidig.
- **Sertifikater**, med selskapets egen PKI (offentlig nøkkelinfrastruktur) for kryptert og tiltrodd kommunikasjon.
- **Hybrid mot Azure**, der det lokale nettet kobles til skyen med en kryptert tunnel.

## Sikkerhet og drift
Når alt virker, skal det sikres. Studentene reduserer angrepsflaten med hardening (å fjerne og stenge alt som ikke trengs) og må vise med målinger at tiltakene faktisk har effekt. Etterpå automatiserer de driften med PowerShell, og ansatte får tilgang til programmene sine gjennom Remote Desktop Services.

## Til slutt: ødelegg det
Én av serverne bygges inn fra første uke og brukes gjennom hele semesteret. Den får navn, rettigheter og sertifikater, blir feilkonfigurert med vilje, og i siste økt blir den ofret. Studentene må gjenopprette den fra backup.

En backup er ikke bevist før den er testet med restore. Den erfaringen er det mange som får først på jobb, ofte på en dårlig dag. Hos oss får studentene den i labben.
