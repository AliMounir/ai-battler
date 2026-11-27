# Arena – Model selection, measured

**LLMs nebeneinander testen statt raten.** Arena schickt denselben Prompt parallel an mehrere Sprachmodelle und misst live, was für die Modellwahl wirklich zählt: **Time-to-first-Token, Tokens pro Sekunde, Gesamtdauer, Tokenverbrauch und Kosten pro Lauf**. Dazu kommt eine eigene Bewertung je Antwort.

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![DeepInfra](https://img.shields.io/badge/DeepInfra_API-2563EB?style=flat-square)

**Live-Demo:** https://ai-battler-two.vercel.app

<!-- Screenshot einfügen: docs/screenshot.png -->

## Funktionen

- **Compare:** ein Prompt, mehrere Modelle als parallele „Lanes“ mit Streaming. Pro Lane siehst du Antwort, Reasoning (falls vorhanden), Abbruchgrund und Fehler.
- **Messwerte je Lauf:** TTFT, Tokens/s, Gesamtdauer, Prompt- und Completion-Tokens (auch gecachte), Kosten. Bei jedem Wert ist die Quelle sichtbar: vom Anbieter gemeldet, aus dem Katalog geschätzt oder unbekannt.
- **Katalog:** alle verfügbaren Modelle mit Kontextlänge, Quantisierung, Preis und Deprecation-Hinweisen, als Tabelle oder Karte.
- **Runs:** frühere Vergleiche nachvollziehen und Antworten bewerten.
- **Service-Tiers:** Vergleich von Standard, Priority und Flex, sofern das Modell sie anbietet.

## Technik & Entscheidungen

| Thema | Umsetzung |
|---|---|
| Anbindung | OpenAI-kompatible Chat-Completions-API von DeepInfra mit Streaming (`app/lib/deepinfra.ts`) |
| Messlogik | Reine Funktionen in `app/lib/lab-metrics.ts`. **Ein unbekannter Wert wird nie als 0 behandelt**, sonst wären Vergleiche verzerrt |
| Reihenfolge | Stabile Modellreihenfolge über `app/lib/model-order.ts` |
| Tests | `tests/`: Messlogik, API-Client, Modellreihenfolge, Kontrast (Barrierefreiheit), gerendertes HTML |
| Hosting | Next.js 16 über vinext auf Cloudflare (Worker), optional D1/Drizzle |

## Lokal starten

```bash
npm install
npm run dev
npm test
```

Den API-Key für DeepInfra trägst du in der lokalen Umgebung ein. **Keys nie committen.**

## Warum dieses Projekt?

Wer KI-Anwendungen baut, wählt ständig Modelle aus: schnell und günstig für die Stimme, stark für die Arbeit im Hintergrund. Arena macht diese Entscheidung messbar statt gefühlsbasiert.
