# FleetPilot — emma hackathon 2026 (Showcases)

Agentowa orkiestracja flotą GPU w wielu chmurach przez API emma: wdrażanie,
optymalizacja kosztów i sprzątanie obciążeń GPU przez serwer MCP, CLI oraz
deterministyczny planer.

- **Track:** Showcases (solo)
- **Deadline:** 2026-12-01 23:59 CET
- **Wymagane:** publiczne repo + 90-sekundowe demo wideo pokazujące realne
  provisionowanie przez API/SDK emma i pierwsze uruchomienie.
- **Stack:** Node.js >= 22, TypeScript 5.7

## Szybki start

```bash
npm install
npm run typecheck
npm test          # build + node --test
npm run demo      # tryb offline (planer)
npm run live      # realne wywolania API emma (wymaga poswiadczen)
npm run mcp       # uruchom serwer MCP
```

## Struktura

- `src/` — kod zrodlowy (CLI, serwer MCP, planer)
- `TESTS.md` — zakres testow
- `DEMO-VIDEO-SCRIPT.md` — scenariusz 90-sekundowego demo
- `SUBMISSION-KIT.md` — wymagania i przebieg zgloszenia
- `RESEARCH.md` — notatki o emma i kryteriach oceny
- `WORK-STATE.md` — biezacy stan prac

## Stan

Projekt w iteracji. Zanim zgloszenie bedzie gotowe: potwierdzic dzialanie
realnego provisioningu emma (live), nagrac demo, opublikowac repo i przejsc
formularz na hackathon.emma.ms. Szczegoly i lista blokerow: `SUBMISSION-KIT.md`.

Licencja: MIT.
