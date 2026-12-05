---
layout: post
date: 2026-12-02 12:10:00 +0100
title: "Lokal LLM og MCP-server for drift"
omrade: labben
tags: [linux, ai, mcp, python]
---
I Linux-faget undersøker studentene om en lokal språkmodell kan støtte driften, uten at data sendes til eksterne tjenester.

## Lokal LLM
En LLM (Large Language Model, språkmodell) installeres med Ollama og kjører som en systemd-tjeneste på en Linux-server.

## MCP-server
Studentene programmerer en MCP-server (Model Context Protocol, standard for å gi en språkmodell tilgang til verktøy) i Python. Den eksponerer et begrenset sett verktøy for diskbruk, tjenestestatus og logger, styrt av en allowlist (liste over tillatte operasjoner).

## Grensetester og risikovurdering
Studentene tester om modellen kan fås til å utføre operasjoner utenfor allowlisten, og dokumenterer at kontrollene holder. Leveransen inkluderer en risikovurdering av å gi en AI-agent tilgang til produksjonsservere, med prinsippet om minste privilegium (least privilege) som utgangspunkt.
