---
layout: post
title: "Skytjenester: containere, Kubernetes og kode som bygger infrastruktur"
omrade: undervisning
steg: 5
aar: "Siste år"
tags: [sky, docker, kubernetes, terraform]
---
Siste studieår starter med et spørsmål: Hva skal et selskap drifte selv, og hva bør det leie?

## Container først
Studentene pakker en applikasjon som container med Docker, deler den gjennom et registry (et lager for container-images) og kjører den. Det samme image-et virker likt på en bærbar PC, på en server og i skyen.

## Orkestrering
Deretter flyttes appen til en Kubernetes-klynge med k3s (en lett utgave av Kubernetes), som studentene setter opp selv. Der skalerer de appen, oppdaterer den mens den kjører, og ser at klyngen starter tjenesten på nytt av seg selv når noe går galt.

## Infrastruktur som kode
Med Terraform beskrives infrastrukturen i kode i stedet for å klikkes fram. Da kan oppsettet gjenskapes, gjennomgås og versjonsstyres på samme måte som et program.

## On-prem eller sky?
Til slutt skal studentene kunne forklare forskjellen på IaaS, PaaS og SaaS. De skal også kunne argumentere for når det lønner seg å drifte selv, og når det er bedre å kjøpe tjenesten. Alt dette skjer i skolens egen lab, så studentene trenger ikke kredittkort eller skykreditt.
