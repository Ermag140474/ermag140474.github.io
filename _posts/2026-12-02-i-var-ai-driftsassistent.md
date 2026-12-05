---
layout: post
date: 2026-12-02 12:10:00 +0100
title: "Lokal LLM og MCP-server for drift"
omrade: labben
tags: [linux, ai, mcp, python]
---
I Linux-faget skal studentene finne ut om en AI kan hjelpe driftsvakta, uten at noen data forlater huset.

De installerer en språkmodell lokalt med Ollama og kjører den som en vanlig tjeneste på en Linux-server. Deretter programmerer de i Python sin egen MCP-server (Model Context Protocol, en standard som gir en AI tilgang til utvalgte verktøy). Gjennom den kan AI-en svare på spørsmål om diskbruk, tjenester og logger, men bare innenfor en liste over hva den har lov til.

Den viktigste delen av oppgaven er grensetestene. Studentene prøver å få AI-en til å gjøre noe den ikke skal, og viser at sikringene holder. Til slutt skriver de en risikovurdering av hva det innebærer å la en AI røre en server.
