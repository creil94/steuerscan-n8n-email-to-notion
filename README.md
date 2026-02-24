# Steuerscan · E-Mail → Notion Workflow

Fertiger **n8n Workflow**, der Rechnungs-E-Mails automatisch auf steuerliche Absetzbarkeit prüft und die Ergebnisse in einer Notion-Datenbank speichert — powered by [Steuerscan](https://www.steuerscan.de).

![n8n Workflow: E-Mail Rechnungen automatisch in Notion speichern](workflow_overview.png)

> 6 Nodes: IMAP-Postfach lesen → Anhänge filtern (parallel) → Steuerscan API → In Notion speichern

---

## Was macht der Workflow?

1. **E-Mails lesen** — Liest IMAP-Postfach nach Rechnungs-E-Mails (Filter: "rechnung", "bestellung", "invoice", "order", letzte 50 Tage)
2. **Anhänge prüfen** — Prüft bis zu 2 Anhänge pro E-Mail auf unterstützte Dateiformate (PDF, JPG, PNG, HEIC, HEIF)
3. **KI-Analyse** — Sendet jeden Anhang an die [Steuerscan API](https://www.steuerscan.de) (`POST https://api.steuerscan.de/api/v1/process`)
4. **Ergebnis erhalten** — API gibt zurück: `absetzbar` (Ja/Nein), `Kategorie`, `Begründung`
5. **In Notion speichern** — Speichert das Ergebnis als neuen Eintrag in Ihrer Notion-Datenbank

## Das Ergebnis in Notion

![Notion-Datenbank mit automatisch analysierten Rechnungen](notion_result.png)

Alle Rechnungen werden automatisch kategorisiert mit Absetzbarkeit, Kategorie und ausführlicher Begründung.

---

## Voraussetzungen

- **n8n** (Cloud oder Self-Hosted, Version ≥ 1.0)
- **IMAP-E-Mail-Zugang** (Gmail, Outlook, GMX, Web.de, Posteo oder jeder andere IMAP-Anbieter)
- **Steuerscan API-Schlüssel** — [kostenlos registrieren](https://www.steuerscan.de/register) (5 Credits gratis)
- **Notion-Konto** mit API-Integration und einer Datenbank

---

## Einrichtung in 4 Schritten

### Schritt 1: Notion-Datenbank anlegen

Erstellen Sie eine neue Notion-Datenbank mit folgenden Spalten:

| Spalte | Typ | Beschreibung |
|---|---|---|
| `Versender` | Title | E-Mail-Absender (Pflichtfeld) |
| `E-Mail-Datum` | Date | Eingangsdatum der E-Mail |
| `absetzbar` | Select | Werte: "absetzbar" / "nicht absetzbar" |
| `Kategorie` | Rich Text | Steuerliche Kategorie (z.B. Arbeitsmittel) |
| `Begründung` | Rich Text | Ausführliche Erklärung der Einschätzung |
| `Analysedatum` | Date | Zeitpunkt der Steuerscan-Analyse |
| `message-id` | Rich Text | E-Mail Message-ID (zur Deduplizierung) |

### Schritt 2: Steuerscan API-Schlüssel erstellen

1. [Kostenlos bei Steuerscan registrieren](https://www.steuerscan.de/register) (5 Gratis-Credits)
2. Im Dashboard unter **API-Schlüssel** einen neuen Schlüssel anlegen
3. Den Schlüssel kopieren — er wird nur einmal angezeigt

### Schritt 3: Workflow importieren und konfigurieren

Laden Sie `workflow.json` herunter und importieren Sie sie in n8n (**Workflows → Import from file**).

Anschließend folgende Credentials konfigurieren:

| Node | Credential | Was eintragen |
|---|---|---|
| `Read Emails from INBOX` | IMAP Account | Host, Port, Benutzername, Passwort Ihres E-Mail-Postfachs |
| `Steuerscan Attachment 0` | Header Auth | Name: `X-API-Key`, Value: Ihr Steuerscan API-Schlüssel |
| `Steuerscan Attachment 1` | Header Auth | Name: `X-API-Key`, Value: Ihr Steuerscan API-Schlüssel |
| `Save in Notion` | Notion API | Notion Integration Token + Datenbank-ID |

**Notion-Datenbank-ID** finden Sie in der URL Ihrer Datenbank:
```
https://www.notion.so/IhreWorkspace/[DATENBANK-ID]?v=...
```

### Schritt 4: Testen und aktivieren

1. Workflow einmal **manuell ausführen** und prüfen, ob Daten korrekt in Notion ankommen
2. Bei Erfolg: Workflow **aktivieren** für automatische Verarbeitung

---

## Workflow-Nodes im Detail

```
Read Emails from INBOX (IMAP)
  ↓
Check Attachment 0 (IF)    Check Attachment 1 (IF)
  ↓                          ↓
Steuerscan Attachment 0    Steuerscan Attachment 1
  ↓                          ↓
         Save in Notion
```

**IMAP-Node**
- Betreff-Filter: "rechnung", "bestellung", "invoice", "order"
- Zeitraum: dynamisch (letzte 50 Tage)
- Anhänge werden automatisch heruntergeladen

**IF-Nodes (parallele Anhangsprüfung)**
- Zwei parallele Nodes prüfen Anhang 0 und Anhang 1
- Unterstützte MIME-Types: `application/pdf`, `image/jpeg`, `image/png`, `image/heic`, `image/heif`

**HTTP Request (Steuerscan API)**
```
Method:  POST
URL:     https://api.steuerscan.de/api/v1/process
Auth:    Header Auth (X-API-Key: <Ihr-API-Schlüssel>)
Body:    Form-Data
         - file: Anhang-Datei
         - job_description: (optional) Ihre Tätigkeit
```

**Notion-Node (Feldzuordnung)**
```
Versender     ← E-Mail Absender
E-Mail-Datum  ← E-Mail Datum
absetzbar     ← "absetzbar" / "nicht absetzbar"
Kategorie     ← results.kategorie
Begründung    ← results.grund
Analysedatum  ← aktueller Zeitpunkt
message-id    ← E-Mail Message-ID
```

---

## Kosten

Jede Analyse verbraucht **1 Steuerscan-Credit**. Credits verfallen nie und können flexibel nachgekauft werden.

→ [Preise ansehen](https://www.steuerscan.de/pricing) | [Kostenlos registrieren (5 Credits gratis)](https://www.steuerscan.de/register)

---

## Datenschutz

Steuerscan verarbeitet Dokumente auf **EU-Servern in Frankfurt** und löscht sie sofort nach der Analyse. Keine Daten werden gespeichert oder für KI-Training verwendet. [Datenschutzerklärung](https://www.steuerscan.de/datenschutz)

---

## Häufige Fragen

**Welche E-Mail-Anbieter werden unterstützt?**
Jeder Anbieter mit IMAP-Zugang: Gmail, Outlook, Yahoo, GMX, Web.de, Posteo und alle weiteren IMAP-kompatiblen Dienste.

**Funktioniert das mit n8n Self-Hosted?**
Ja, der Workflow funktioniert mit n8n Cloud und selbst gehosteten Instanzen. Voraussetzung: ausgehende HTTPS-Requests möglich.

**Welche Dateiformate werden unterstützt?**
PDF, JPG, JPEG, PNG, HEIC und HEIF. Maximale Dateigröße: 10 MB pro Anhang.

**Kann ich den Workflow anpassen?**
Ja, vollständig. Sie können Betreff-Filter ändern, weitere Nodes ergänzen (z.B. Slack-Benachrichtigungen) oder die Notion-Datenbank um eigene Felder erweitern.

---

## Weitere Ressourcen

- [Steuerscan.de](https://www.steuerscan.de) — KI-gestützte Steueranalyse für Selbstständige und Freiberufler
- [Alle n8n Integrationen](https://www.steuerscan.de/integrationen/n8n) — weitere fertige Workflows
- [Vollständige Anleitung](https://www.steuerscan.de/integrationen/n8n/email-notion) — mit Screenshots und Erklärungen

---

## Lizenz

MIT License — frei verwendbar und anpassbar.
