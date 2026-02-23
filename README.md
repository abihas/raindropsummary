# Raindrop Bookmark Samenvatting → Obsidian via Nextcloud

Een n8n workflow die automatisch nieuwe Raindrop.io bookmarks met de tag **privé** samenvat via Claude AI en opslaat als Obsidian-compatibel markdown op Nextcloud.

## Wat doet de flow?

```
Raindrop.io (tag: privé)
  → URL ophalen
  → HTML naar tekst
  → Claude AI samenvatting (Nederlands)
  → Obsidian markdown
  → Nextcloud: 3. Referentie/{onderwerp}/{titel}.md
```

Elke 15 minuten worden nieuwe bookmarks opgehaald. Alleen bookmarks die **nieuwer** zijn dan de vorige run worden verwerkt (deduplicatie via static data).

---

## Vereisten

- n8n instance (v1.0 of hoger)
- [Raindrop.io](https://raindrop.io) account met API token
- [Anthropic API](https://console.anthropic.com) key
- Nextcloud instance met WebDAV toegang
- Obsidian vault gesynchroniseerd via Nextcloud, map `3. Referentie` aangemaakt

---

## Installatie

### Stap 1 — Importeer de workflow in n8n

1. Ga naar **n8n → Workflows → Import**
2. Upload `raindrop-samenvatting-flow.json`
3. De workflow verschijnt als inactief

### Stap 2 — Stel credentials in

Maak de volgende 3 credentials aan in n8n (**Settings → Credentials → Add Credential**):

#### Raindrop API Token
| Veld | Waarde |
|------|--------|
| Type | **Header Auth** |
| Name | `Raindrop API Token` |
| Header Name | `Authorization` |
| Header Value | `Bearer jouw_raindrop_token` |

> Haal je token op via [Raindrop.io → Settings → Integrations → Create new app](https://app.raindrop.io/settings/integrations)

#### Anthropic API Key
| Veld | Waarde |
|------|--------|
| Type | **Header Auth** |
| Name | `Anthropic API Key` |
| Header Name | `x-api-key` |
| Header Value | `jouw_anthropic_api_key` |

> Haal je key op via [console.anthropic.com](https://console.anthropic.com)

#### Nextcloud
| Veld | Waarde |
|------|--------|
| Type | **Basic Auth** |
| Name | `Nextcloud` |
| Username | jouw Nextcloud gebruikersnaam |
| Password | jouw Nextcloud wachtwoord (of app-wachtwoord) |

> **Tip:** Gebruik een Nextcloud app-wachtwoord voor extra veiligheid: Nextcloud → Instellingen → Beveiliging → App-wachtwoorden

### Stap 3 — Configureer de workflow

Open de node **Laad & Update Sync Tijd** en pas bovenaan de drie configuratiewaarden aan:

```javascript
const NEXTCLOUD_BASE_URL = 'https://jouw.nextcloud.nl';   // ← aanpassen
const NEXTCLOUD_GEBRUIKER = 'jouwgebruikersnaam';          // ← aanpassen
const NEXTCLOUD_VAULT_PAD = '3. Referentie';               // ← aanpassen indien anders
```

### Stap 4 — Koppel credentials aan nodes

In n8n, open de volgende nodes en selecteer de juiste credential:

| Node | Credential |
|------|-----------|
| Raindrop API | `Raindrop API Token` |
| Claude Samenvatting | `Anthropic API Key` |
| Maak Map Aan | `Nextcloud` |
| Sla Op in Nextcloud | `Nextcloud` |

### Stap 5 — Test de workflow

1. Voeg een bookmark toe in Raindrop.io met de tag **privé**
2. Open de workflow in n8n
3. Klik op **Test workflow** (de knop rechtsboven)
4. Controleer of er een `.md` bestand is aangemaakt in Nextcloud onder `3. Referentie/`

### Stap 6 — Activeer de workflow

Zet de toggle bovenaan de workflow op **Active**. De flow draait nu automatisch elke 15 minuten.

---

## Resultaat in Obsidian

Bestanden worden opgeslagen als:

```
3. Referentie/
├── Technologie/
│   └── Artikel over AI en de toekomst.md
├── Gezondheid/
│   └── Nieuwe studie slaap en geheugen.md
└── Financien/
    └── Belastingaangifte tips 2025.md
```

Elke note heeft Obsidian YAML frontmatter en een gestructureerde inhoud:

```markdown
---
title: "Artikel over AI en de toekomst"
url: "https://voorbeeld.nl/artikel"
datum: "2025-01-15"
bron: raindrop
raindrop_id: 123456789
tags:
  - privé
  - technologie
onderwerp: "[[Technologie]]"
sleutelwoorden:
  - kunstmatige intelligentie
  - machine learning
---

# Artikel over AI en de toekomst

## Samenvatting

Het artikel bespreekt de snelle ontwikkeling van AI-systemen en...

## Kernpunten

- AI modellen worden steeds krachtiger maar ook energieverslindender
- Ethische vraagstukken rondom AI blijven onbeantwoord
- Nederlandse bedrijven lopen achter op internationaal gebied

## Bron

- [Artikel over AI en de toekomst](https://voorbeeld.nl/artikel)
```

---

## Hoe werkt de deduplicatie?

De workflow slaat het tijdstip van elke run op als `lastSyncTime` in de n8n static data. Bij de volgende run worden alleen bookmarks opgehaald die **nieuwer** zijn dan dat tijdstip.

Het tijdstip wordt **aan het begin** van elke run bijgewerkt. Dit betekent:
- Bookmarks die tijdens een run worden toegevoegd, worden in de volgende run meegenomen
- Als een run mislukt, worden die bookmarks **niet** opnieuw verwerkt (acceptabel voor persoonlijk gebruik)

Om de sync-tijd te resetten (bijv. om alle bestaande privé bookmarks opnieuw te verwerken):
1. Ga naar n8n → Workflows → kies deze workflow
2. Voer uit: in een Code node, voeg tijdelijk `delete staticData.lastSyncTime;` toe en run éénmalig

---

## Onderwerpen (mappen)

Claude AI bepaalt automatisch het meest passende onderwerp op basis van de inhoud. Standaardkeuzes zijn:

`Technologie` · `Wetenschap` · `Business` · `Gezondheid` · `Cultuur` · `Financien` · `Onderwijs` · `Politiek` · `Overig`

Claude mag ook **nieuwe onderwerpen** aanmaken (max 2 woorden). Nieuwe mappen worden automatisch aangemaakt in Nextcloud.

---

## Probleemoplossing

### Geen bestanden aangemaakt
- Controleer of de bookmark daadwerkelijk de tag `privé` heeft (kleine letters, met accent)
- Controleer de Raindrop API credential (test via Postman of curl)
- Bekijk de n8n execution log voor foutmeldingen

### Fout bij Nextcloud upload
- Controleer of `3. Referentie` bestaat in Nextcloud
- Controleer gebruikersnaam en wachtwoord in de Nextcloud credential
- Test WebDAV toegang: `curl -u gebruiker:wachtwoord -X PROPFIND https://jouw.nextcloud.nl/remote.php/dav/files/gebruiker/`

### Pagina kan niet worden opgehaald (timeout)
- Dit is normaal voor paywalled content, JavaScript-heavy sites, of trage servers
- De workflow gaat door en gebruikt het Raindrop excerpt als fallback

### Claude geeft geen valide JSON terug
- De fallback is ingebouwd: het antwoord wordt dan als platte tekst in `samenvatting` gezet, met `onderwerp: Algemeen`
- Controleer de Anthropic API key

---

## Workflow overzicht

| # | Node | Type | Beschrijving |
|---|------|------|-------------|
| 1 | Elke 15 Minuten | Schedule Trigger | Start de flow elke kwartier |
| 2 | Laad & Update Sync Tijd | Code | Haalt `lastSyncTime` op, schrijft nieuwe waarde terug |
| 3 | Raindrop API | HTTP Request | Haalt bookmarks op met tag `#privé` |
| 4 | Filter & Splits | Code | Filtert op aanmaakdatum, splitst in losse items (fan-out) |
| 5 | Haal Pagina Op | HTTP Request | Laadt de URL op (timeout 15s, continueOnFail) |
| 6 | Extraheer Tekst & Bouw Prompt | Code | Stript HTML, bouwt Claude API request |
| 7 | Claude Samenvatting | HTTP Request | Vraagt samenvatting + categorisering aan Claude |
| 8 | Verwerk & Formatteer | Code | Bouwt Obsidian markdown + berekent Nextcloud pad |
| 9 | Maak Map Aan | HTTP Request | WebDAV MKCOL — map aanmaken indien nodig |
| 10 | Sla Op in Nextcloud | HTTP Request | WebDAV PUT — slaat `.md` bestand op |
