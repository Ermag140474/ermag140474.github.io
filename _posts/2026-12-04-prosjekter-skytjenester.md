---
layout: post
date: 2026-12-04 21:10:00 +0100
title: "Studentprosjekter i skytjenester"
omrade: studentprosjekter
tags: [sky]
---
I skytjenester følger studentene en applikasjon fra den første containeren til den kjører i en klynge som er satt opp med kode.

1. **Første container.** Studentene setter opp en Docker-VM med sitt eget registry (lager for container-images).
2. **Din egen containeriserte app.** De skriver en Dockerfile, bygger et eget image og kjører en app med flere containere i docker compose. Image-et tagges og pushes til registryet.
3. **Manifester og terraform plan.** Infrastrukturen beskrives med Terraform, og appen beskrives med Kubernetes-manifester (pod, deployment og service).
4. **Hele livsløpet.** Klyngenodene provisjoneres med `terraform apply`, og appen deployes på k3s. Studentene skalerer den, kjører en rullende oppdatering og ser self-healing (klyngen starter feilede containere på nytt). Til slutt rives alt med `terraform destroy`.
