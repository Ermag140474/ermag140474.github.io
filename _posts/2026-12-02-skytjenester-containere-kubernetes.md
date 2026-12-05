---
layout: post
title: "Skytjenester: containere, Kubernetes og Infrastructure as Code"
omrade: undervisning
steg: 5
aar: "3. år"
tags: [sky, docker, kubernetes, terraform]
---
Tredje studieår starter med vurderingen av hva som bør driftes on-premises (lokalt) og hva som bør kjøpes som tjeneste.

## Containere
Studentene pakker en applikasjon som container-image med Docker, publiserer det til et eget registry (lager for container-images) og kjører det. Imaget kjører likt på klient, server og i sky.

## Orkestrering
Applikasjonen flyttes til en Kubernetes-klynge med k3s (lettvektsdistribusjon av Kubernetes). Studentene skalerer, kjører rullende oppdateringer (rolling updates) og observerer self-healing (automatisk restart av feilede pods).

## Infrastructure as Code
Infrastrukturen beskrives deklarativt med Terraform. Oppsettet kan dermed reproduseres, gjennomgås og versjonsstyres med Git.

## Tjenestemodeller
Studentene skal kunne forklare IaaS, PaaS og SaaS, og vurdere on-premises mot sky ut fra kostnad, kontroll og drift. All praksis foregår i skolens egen lab.
