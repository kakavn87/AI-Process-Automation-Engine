# AI Process Automation Engine

> **Senior-Fullstack- und AI-Engineering-Portfolio-Projekt** – reale Geschäftsprozesse in strukturierte, überprüfbare und automatisierbare Workflows überführen.

[![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Angular](https://img.shields.io/badge/Angular-19-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![RAG](https://img.shields.io/badge/RAG-Qdrant-FF4F64)](https://qdrant.tech/)
[![LLM Gateway](https://img.shields.io/badge/LLM-LiteLLM-111827)](https://www.litellm.ai/)

## Was macht das Projekt?

**Geschäftsprozess beschreiben → mit KI analysieren → Automatisierungspotenziale erkennen → fehlende Informationen klären → vorgeschlagenen Workflow erzeugen → menschliche Freigabe einholen → Ausführung simulieren.**

Das Projekt basiert bewusst auf **Human-in-the-Loop-Automatisierung**, anstatt von der KI erzeugte Aktionen blind auszuführen.

### Architektur

```text
Angular 19
    │
    ▼
FastAPI ──► Process Analysis Engine
    │              │
    │              ├── LLM / LiteLLM
    │              ├── RAG / Qdrant
    │              └── Deterministischer Python-Fallback
    │
    ▼
PostgreSQL / SQLAlchemy / Alembic
    │
    ▼
Workflow + Freigabe + Ausführungsprotokoll
```

### Highlights

- 🧠 **KI-gestützte Prozessanalyse** mit strukturierten Pydantic-Ausgaben
- 📄 **Dokumenten- und Diagrammimport** für PDF-, Office-, Tabellen- und Bilddateien
- 🔎 **Session-basiertes RAG** mit Qdrant
- 🤖 **LiteLLM / OpenAI-kompatibles Gateway**
- 🧩 **Angular Signals** für den Frontend-State
- 🛡️ **Menschliche Freigabestufen** vor der Ausführung
- 📊 **Monitoring von KI-Nutzung und Tokens**
- 🔌 **Connector-Architektur** für zukünftige Business-Integrationen
- 🐍 **Python-Datenverarbeitungs-Engine** für CSV/XLSX-Analysen
- 🧪 **Deterministischer Fallback**, damit die Demo auch ohne LLM-API ausgeführt werden kann
- 🚀 **Render-Deployment** mit Schutzmechanismen für Preview-Umgebungen

## Warum wurde das Projekt entwickelt?

Das Projekt zeigt, wie ich AI-gestützte Softwareentwicklung über einen einfachen Chatbot hinaus angehe:

**Product Thinking + Backend-Architektur + Frontend-Entwicklung + Datenverarbeitung + RAG + LLM-Integration + Security Boundaries + Deployment.**

---

AI Process Optimierung ist ein Portfolio-MVP, das natürlichsprachliche Beschreibungen von Geschäftsprozessen in strukturierte Workflow-Vorschläge überführt. Es unterstützt optional Workspace-Authentifizierung und mandantenbezogene Datensätze, erzwingt eine menschliche Freigabe und protokolliert simulierte Ausführungsereignisse.

## Was dieses Projekt demonstriert

- **Python / FastAPI**-Backend, strukturiert nach API-Routen, Application Services, Process-Analysis-Engine, Connector-Grenzen, Schemas und SQLAlchemy-Persistenzmodellen.
- **Angular 19** als eigenständiges Frontend mit Angular Signals für Prozess- und Ausführungszustände.
- **OpenAI Responses API oder OpenAI-kompatibles Gateway** (einschließlich LiteLLM Proxy) mit Pydantic Structured Outputs für KI-basierte Prozesserkennung und Workflow-Generierung.
- **Dokumentenimport** für PDF, DOCX, PPTX, XLSX, CSV, TXT, Markdown und gängige Bildformate. Text wird im Arbeitsspeicher extrahiert; TIFF-Bilder, Diagramme und gescannte PDF-Seiten können an ein vision-fähiges Modell übergeben werden.
- **Optionale AI-Plattform** mit LiteLLM Proxy und OpenWebUI über ein lokales Docker-Compose-Profil.
- **Regelbasierter Fallback**, sodass die Demo auch ohne konfigurierte OpenAI-API oder bei vorübergehender Nichterreichbarkeit der API verfügbar bleibt.
- **Human-in-the-Loop-Freigabeprozess**: Ausführungsanfrage erstellen, Workflow-Schritte prüfen, genehmigen oder ablehnen und eine Entscheidungsnotiz speichern.
- **Serverseitige Sicherheitsvalidierung**, die vor E-Mail-, Teams- oder Benachrichtigungsschritten eine menschliche Freigabe verlangt.
- **Nur simulierte Ausführung**: Freigegebene Schritte erzeugen ein Ereignisprotokoll; es werden keine echten E-Mails, Teams-Nachrichten oder externen Geschäftsaktionen ausgelöst.
- **Python-Engine für tabellarische Daten** zur CSV/XLSX-Analyse im Arbeitsspeicher, Erkennung fehlender Werte, numerischen Zusammenfassungen, Duplikatbereinigung und Erstellung bereinigter Vorschauen ohne LLM-API.
- **Connector-Grenzen** für Outlook, Dokumentenverarbeitung, Tabellen und Teams. Diese Integrationen sind geplant, aber noch nicht als echte Live-Verbindungen implementiert.

> Dies ist ein Portfolio-MVP und noch keine produktionsreife mandantenfähige Automatisierungsplattform. Authentifizierung/Autorisierung, Mandantenisolierung, produktive Datenbankbereitstellung und echte Connector-Implementierungen müssen abgeschlossen sein, bevor reale Kundenprozesse verarbeitet werden.

## LLM-Konfiguration

Das Backend verwendet die OpenAI **Responses API** und schema-konforme Pydantic-Ausgaben. Das gemeinsame Standardmodell ist `gpt-6-luna`; es kann über `OPENAI_MODEL` geändert werden. Mit `OPENAI_ANALYSIS_MODEL` und `OPENAI_OPTIMIZATION_MODEL` können optional ein schnelleres Modell für die erste Analyse und ein leistungsfähigeres Modell für die Optimierung nach der Klärung ausgewählt werden. Bleibt eine der Variablen leer, wird erneut `OPENAI_MODEL` verwendet. Es dürfen nur Aliase verwendet werden, die beim konfigurierten Provider oder LiteLLM-Gateway verfügbar sind. Über `OPENAI_BASE_URL` kann optional ein OpenAI-kompatibles Gateway wie LiteLLM Proxy verwendet werden. Bei Verwendung eines Gateways muss `OPENAI_API_KEY` ein Least-Privilege-Virtual-Key sein, der vom Gateway bereitgestellt wurde. Der eigentliche Provider-API-Key darf niemals an den Browser übertragen werden.

Der deterministische Analyzer liefert weiterhin den grundlegenden Automatisierungs-Score und die kanonischen Signale. Wenn ein API-Key konfiguriert ist, erzeugt das LLM die Prozesszusammenfassung, den aktuellen Prozess, Automatisierungspotenziale, Integrationen, Risiken, Annahmen, Fragen und den vorgeschlagenen Workflow.

Setze `OPENAI_API_KEY` in der Backend-Umgebung. Der Key darf niemals in Git committed oder im Angular-Frontend hinterlegt werden.

### Lokale Einrichtung

Kopiere `backend/.env.example` nach `backend/.env` und füge deinen API-Key hinzu:

```env
OPENAI_API_KEY=your-api-key
OPENAI_MODEL=gpt-6-luna
# Optional: schnelleres/günstigeres Modell für die erste Analyse.
OPENAI_ANALYSIS_MODEL=
# Optional: leistungsfähigeres Modell für die Optimierung nach der Klärung.
OPENAI_OPTIMIZATION_MODEL=
```

Wenn `OPENAI_API_KEY` leer ist, liefert die API `llmUsed: false` und verwendet deterministische Regeln. Bei einem erfolgreichen Modellaufruf wird `llmUsed: true` zurückgegeben. Schlägt die Modellanfrage fehl, protokolliert das Backend den Fehler und fällt auf die deterministische Analyse zurück.

### Render-Konfiguration

Öffne im Render Dashboard die Seite **Environment** des Backend-Services und füge hinzu:

- `OPENAI_API_KEY`: Provider-API-Key oder Least-Privilege-LiteLLM-Virtual-Key (Secret)
- `OPENAI_MODEL`: gemeinsamer Standard-Modellalias
- `OPENAI_ANALYSIS_MODEL`: optionaler schneller Modellalias für Schritt 1
- `OPENAI_OPTIMIZATION_MODEL`: optionaler Modellalias für Schritt 3; kann leistungsfähiger als das Analysemodell sein
- `OPENAI_BASE_URL`: optionales privates OpenAI-kompatibles Gateway, z. B. LiteLLM mit `https://gateway.example/v1`
- `OPENWEBUI_URL`: optionale URL eines separat bereitgestellten OpenWebUI-Portals

Speichere die Environment-Änderungen, um ein neues Deployment auszulösen. Der Frontend-Code erhält den API-Key niemals.

## Workspace-Authentifizierung und Mandantenisolierung

Die Workspace-Authentifizierung ist optional und **standardmäßig deaktiviert**, damit die öffentliche Portfolio-Demo weiterhin ohne Login funktioniert. Um sie in einem Backend-Deployment zu aktivieren, müssen folgende geheimen Environment-Variablen konfiguriert werden:

- `AUTH_ENABLED=true`
- `JWT_SECRET_KEY`: kryptografisch zufälliges Secret mit mindestens 32 Zeichen.
- `BOOTSTRAP_ADMIN_EMAIL`: E-Mail-Adresse des ersten Workspace-Besitzers.
- `BOOTSTRAP_ADMIN_PASSWORD`: Passwort des ersten Besitzers (mindestens 12 Zeichen).
- `BOOTSTRAP_TENANT_NAME`: optionaler Anzeigename für den initialen Workspace.

Beim ersten authentifizierten Start wird der initiale Workspace mit Besitzer-Mitgliedschaft angelegt, sofern er noch nicht existiert. Das Backend verweigert den Start im Authentifizierungsmodus, wenn das JWT-Secret zu kurz ist oder der initiale Workspace keinen aktiven Besitzer hat. Alle diese Werte müssen als geheime Environment-Variablen des Backend-Services gespeichert werden und werden niemals an Angular übertragen. Pull-Request-Previews deaktivieren die Authentifizierung zwangsweise und entfernen geerbte Production-JWT-/Bootstrap-Secrets.

### Anmeldung und Workspace-Mitgliedschaften

- `GET /api/auth/config` – öffentlicher Bootstrap-Check; liefert nur zurück, ob eine Authentifizierung erforderlich ist.
- `POST /api/auth/login` – prüft E-Mail/Passwort und stellt ein kurzlebiges JWT aus, das an einen Workspace gebunden ist. Gehört ein Konto zu mehreren Workspaces, listet die Antwort die verfügbaren Workspaces auf und der Client übermittelt die ausgewählte `tenant_id`.
- `GET /api/auth/me` – liefert den angemeldeten Benutzer mit Workspace und Rolle.
- `POST /api/auth/invitations` – nur für Owner/Admin; erstellt ein einmal verwendbares Einladungstoken mit einer Gültigkeit von drei Tagen.
- `POST /api/auth/invitations/accept` – akzeptiert eine Einladung und erstellt bzw. aktiviert die Workspace-Mitgliedschaft.

Einladungstokens werden nur einmal an den Workspace-Administrator zurückgegeben. Das MVP versendet keine Einladungs-E-Mails; das Token sollte über einen freigegebenen sicheren Kanal geteilt werden. Passwörter werden als Argon2-Hashes gespeichert. Access-Tokens laufen standardmäßig nach 60 Minuten ab; danach muss sich der Benutzer erneut anmelden.

### Rollen und Datengrenzen

- `owner` / `admin`: verwalten Workspace-Einladungen und können Live-Dispatch autorisieren, sofern diese Funktion unterstützt wird.
- `approver`: kann Ausführungsanfragen genehmigen oder ablehnen.
- `member`: kann Workflows des eigenen Workspaces erstellen und prüfen, sie aber nicht genehmigen oder ablehnen.

Workflow-Sessions, Freigabeausführungen und KI-Nutzungsereignisse enthalten eine `tenant_id`. Session-Abfragen, Antworten, Löschung, Knowledge Search, Ausführungsabfragen/-entscheidungen und Nutzungsanalysen werden gegen den aktiven Workspace gefiltert. Vorhandene Demo-Datensätze werden durch die Alembic-Migration `0002_tenant_identity` dem Standard-Demo-Tenant zugeordnet.

Im Authentifizierungsmodus ist der globale Webhook bewusst deaktiviert, weil er noch nicht pro Workspace konfiguriert werden kann. RAG verwendet weiterhin serverseitig erzeugte Session-IDs als Vektorfilter; jede RAG-API-Anfrage prüft zunächst, ob die Session zum angemeldeten Tenant gehört.

### Noch notwendige Maßnahmen für den Produktivbetrieb

Diese Grundlage enthält noch keine Self-Service-Erstellung von Tenants, Passwort-Reset, MFA, E-Mail-Verifizierung/-Versand, Login-Rate-Limiting, Rotation/Widerruf von Refresh-Tokens oder einen OAuth-/API-Credential-Vault pro Workspace. Die Kundenauthentifizierung darf erst aktiviert werden, wenn die Migration und der Auth-Code im Backend-Deployment vorhanden und die oben genannten Owner-Secrets konfiguriert sind. Die Authentifizierung ist standardmäßig deaktiviert und kann später aktiviert werden, ohne die öffentliche Demo zu verändern.

## API

- `POST /api/processes/analyze` – analysiert eine textuelle Beschreibung eines Geschäftsprozesses.
- `POST /api/processes/analyze-with-documents` – analysiert eine Beschreibung zusammen mit bis zu 8 PDF-, DOCX-, PPTX-, XLSX-, CSV-, TXT-, Markdown-, PNG-, JPG-, WEBP-, TIFF-, Draw.io-, BPMN-, SVG- und XML-Dateien (10 MB pro Datei, insgesamt 25 MB).
- `GET /api/integrations/readiness` – liefert den nicht geheimen Bereitschaftsstatus des AI-Gateways, des optionalen OpenWebUI-Portals und des Business-Connector-Katalogs.
- `POST /api/data-processing/upload` – lädt eine CSV- oder XLSX-Datei (max. 10 MB) zur Datenprofilierung und Erstellung einer bereinigten Vorschau im Arbeitsspeicher hoch.
- `POST /api/executions/` – erstellt einen Ausführungsdatensatz und pausiert bis zur menschlichen Freigabe.
- `GET /api/executions/` – listet Ausführungsdatensätze auf.
- `GET /api/executions/{id}` – ruft einen einzelnen Ausführungsdatensatz ab.
- `POST /api/executions/{id}/approve` – speichert die Genehmigung und eine optionale Notiz und führt den Workflow im Simulationsmodus aus.
- `POST /api/executions/{id}/reject` – lehnt die Anfrage ab und speichert eine optionale Notiz.
- `GET /api/executions/live-readiness` – prüft, ob der vom Administrator konfigurierte Webhook bereit ist.
- `POST /api/executions/{id}/live` – übergibt den genehmigten Workflow nach einer separaten ausdrücklichen Bestätigung an diesen Webhook.

Ausführungsstatus:
- `awaiting_approval`
- `completed` (nur Simulation)
- `rejected`

Nach der Genehmigung werden keine echten E-Mails oder Teams-Nachrichten versendet.

## Interaktiver Workflow-Lebenszyklus

`POST /api/processes/analyze` speichert die Analyse als Workflow-Session und gibt `processSessionId`, `workflowStatus` und `openQuestions` zurück. Die Angular-Anwendung öffnet automatisch die Session-Seite.

Lebenszyklus einer Session:
- `needs_input` – der Benutzer kann die generierten offenen Fragen beantworten. Teilantworten werden gespeichert.
- `processing` – der Server validiert die Antworten und aktualisiert den Workflow-Kontext mit deterministischer Python-Logik.
- `ready_for_approval` – der aktualisierte Workflow ist bereit für die menschliche Prüfung.
- `awaiting_approval` – eine Freigabeanfrage existiert und die Ausführung ist pausiert.
- `completed` / `rejected` / `failed` – endgültige Zustände.

Zusätzliche Endpunkte:
- `GET /api/processes/sessions/{id}` – ruft Session, Antworten, Fragen, Status und Audit-Ereignisse ab.
- `POST /api/processes/sessions/{id}/knowledge/search` – durchsucht ausschließlich die indizierten Dokument-Chunks der aktuellen Process-Session (RAG muss aktiviert sein).
- `DELETE /api/processes/sessions/{id}` – löscht die Session und, sofern vorhanden, deren Qdrant-Vektoren.
- `POST /api/processes/sessions/{id}/answers` – übermittelt Antworten als `{"answers": {"q-id": "value"}}`. Der Server validiert nur bekannte Frage-IDs und erlaubt Teilübermittlungen.
- `POST /api/processes/sessions/{id}/execute` – erstellt die Freigabeanfrage, nachdem die Vorbereitung abgeschlossen ist.
- `GET /api/monitoring/usage` – liefert aggregierte KI-Token-Nutzung und aktuelle Provider-Ereignisse.

Wenn alle erforderlichen Antworten vollständig sind, aktualisiert Python die Prozessspezifikation und den vorgeschlagenen Workflow-Kontext, ohne einen weiteren LLM-Aufruf auszuführen. Danach erstellt der Benutzer ausdrücklich eine Freigabeanfrage. Eine Genehmigung setzt den bestehenden Simulationsablauf fort; eine Ablehnung protokolliert die Entscheidung und führt keine Schritte aus.

## KI-Nutzung und geschätzte Kosten

Jeder OpenAI-Prozessanalyseversuch protokolliert Provider, Modell, Status, Dauer und Token-Nutzung, sofern der Provider entsprechende Nutzungsmetadaten liefert. Fehlgeschlagene Aufrufe werden als Fallback-Ereignisse markiert. Wenn eine Provider-Antwort vorhanden ist, aber die Verarbeitung der strukturierten Ausgabe fehlschlägt, bleiben die Nutzungsmetadaten erhalten.

Die geschätzten Kosten in USD werden nur berechnet, wenn beide folgenden Backend-Variablen konfiguriert sind:
- `OPENAI_INPUT_USD_PER_1M` – Preis pro einer Million Input-Tokens.
- `OPENAI_OUTPUT_USD_PER_1M` – Preis pro einer Million Output-Tokens.

Beide Werte sind standardmäßig nicht gesetzt. Solange keine gültigen Preise konfiguriert sind, zeigt der Monitoring-Endpunkt die Token-Summen, lässt die geschätzten Kosten jedoch offen. Dadurch werden keine Modellpreise erfunden und Token-Schätzungen nicht als Rechnungsbetrag dargestellt.

## Sichere Render-Preview für Pull Requests

Frontend- und Backend-Services verwenden die automatischen Render-Service-Previews für Pull Requests. Der Angular-Build erzeugt vor jedem Deployment `runtime-config.js`:

- Production-Builds verwenden `API_BASE_URL` (oder die konfigurierte Production-Backend-URL).
- PR-Builds erkennen die Render-Werte `IS_PULL_REQUEST` und `RENDER_EXTERNAL_HOSTNAME` und leiten daraus anhand des PR-Suffixes die passende Backend-Preview-URL ab.
- Kann die passende Backend-Preview-URL nicht ermittelt werden, bricht das Frontend sicher ab und verwendet nicht ersatzweise die Production-API.

Auch das Backend erkennt `IS_PULL_REQUEST`:

- Die Preview-CORS-Konfiguration erlaubt ausschließlich die Frontend-Preview desselben PRs, nicht das Production-Frontend oder beliebige Websites.
- Wenn Production derzeit SQLite verwendet, nutzt die Preview eine separate SQLite-Datei auf ihrem eigenen temporären Service-Dateisystem.
- Wenn Production später auf eine externe Datenbank umgestellt wird, startet die Preview nur, wenn `PREVIEW_DATABASE_URL` explizit auf eine separate Testdatenbank gesetzt ist.
- PR-Previews ignorieren den Production-`OPENAI_API_KEY`; für die Preview kann `PREVIEW_OPENAI_API_KEY` gesetzt werden. Andernfalls wird der deterministische Fallback verwendet.

Render-Service-Previews übernehmen zunächst die Einstellungen ihres Basis-Services, einschließlich Environment-Variablen. Füge einer Preview keinen Persistent Disk oder einen gemeinsam genutzten Production-Datenspeicher hinzu. Diese Previews sind temporär und werden beim Mergen oder Schließen des PRs gelöscht. Die Anwendung verfügt weiterhin über keine standardmäßig aktivierte Authentifizierung; gib daher keine echten Kundendaten oder vertraulichen Geschäftsdaten in eine öffentliche Preview ein.

## Schritt 1: Dokumenten- und Diagrammimport

Der Process Builder akzeptiert optionale Quelldateien zusammen mit einer kurzen Beschreibung. Text wird aus PDF, DOCX, PPTX, XLSX, CSV, TXT und Markdown extrahiert. PNG/JPG/WEBP/TIFF-Bilder, SVG, Draw.io- und BPMN/XML-Diagramme, Bilder aus Präsentationsfolien sowie PDF-Seiten mit gescannten oder visuellen Inhalten werden extrahiert bzw. normalisiert und an ein konfiguriertes vision-fähiges Modell übergeben. Hochgeladene Originaldateien werden im Arbeitsspeicher verarbeitet und nicht dauerhaft gespeichert. Wenn optionales RAG aktiviert ist, werden extrahierte Text-Chunks und Quellmetadaten unter der generierten Process-Session-ID in Qdrant gespeichert; der Speicher ist an die Session gebunden und keine wiederverwendbare Knowledge Base über mehrere Workspaces hinweg. Eine ausschließlich aus gescannten Bildern bestehende Eingabe benötigt ein konfiguriertes vision-fähiges Modell. Die Anwendung zeigt Quelldateien und Extraktionswarnungen zusammen mit der Analyse an.

Das Upload-Limit beträgt 8 Dateien, 10 MB pro Datei und 25 MB insgesamt. Office-Archive werden auf Grenzen für die entpackte Größe geprüft. Alle bereitgestellten Dokumentinhalte werden im Analyse-Prompt als nicht vertrauenswürdige Eingaben behandelt.

**Hinweis zu RAG / Vector Store:** Ein optionaler, Qdrant-basierter und Process-Session-bezogener RAG-Service ist implementiert. Er zerlegt extrahierten Dokumenttext unter Berücksichtigung von Quelldatei-/Seitenmetadaten in Chunks, erstellt Embeddings über das konfigurierte OpenAI-kompatible Gateway, filtert die Suche über die serverseitig erzeugte Process-Session-ID, protokolliert Embedding-Token-Nutzung und unterstützt das Löschen der Vektoren einer Session. RAG ist standardmäßig deaktiviert. Für einen öffentlichen Multi-User-Betrieb darf es erst aktiviert werden, wenn Authentifizierung, Tenant-/Workspace-Autorisierung, Zugriffskontrollen für alle Session-Endpunkte, Aufbewahrungsregeln und produktionsreife Löschmechanismen implementiert sind. Das aktuelle MVP bietet noch keine vollständige Kundenidentität oder Tenant-Isolation.

Lokale RAG-Konfiguration (nach dem Kopieren der Backend-Environment-Datei):

```env
RAG_ENABLED=true
QDRANT_URL=http://localhost:6333
QDRANT_COLLECTION=flowpilot_process_knowledge
RAG_EMBEDDING_MODEL=text-embedding-3-small
RAG_VECTOR_SIZE=1536
```

Mit dem enthaltenen LiteLLM-Profil setze `OPENAI_BASE_URL=http://localhost:4000/v1`, `AI_GATEWAY_PROVIDER=litellm`, `OPENAI_MODEL=process-analysis`, `OPENAI_VISION_MODEL=process-vision` und `RAG_EMBEDDING_MODEL=process-embeddings`. Setze `OPENAI_API_KEY` auf einen separaten Least-Privilege-LiteLLM-Virtual-Key. Verwende niemals den LiteLLM-Master-Key in der Anwendung.

## Optionales lokales LiteLLM + OpenWebUI-Profil

Das Backend kann über denselben OpenAI-kompatiblen Responses-API-Client den LiteLLM Proxy aufrufen. OpenWebUI kann dasselbe Gateway für Mitarbeiter-Chat und Assistentenexperimente verwenden. Diese Dienste sind optionale Begleitkomponenten und werden nicht automatisch mit der öffentlichen Render-Demo bereitgestellt.

1. Kopiere `infrastructure/docker/.env.ai-platform.example` nach `infrastructure/docker/.env.ai-platform` und setze einen Provider-API-Key sowie einen langen zufälligen LiteLLM-Master-Key.
   Das Beispiel startet PostgreSQL, LiteLLM, Qdrant und Open WebUI nur lokal. Ändere das Beispiel-Datenbankpasswort und alle Secrets, bevor du etwas außerhalb einer lokalen Entwicklungsumgebung verwendest.
2. Starte LiteLLM und die lokale Key-Datenbank:
   `docker compose --env-file infrastructure/docker/.env.ai-platform -f infrastructure/docker/docker-compose.yml --profile ai-platform up -d litellm`
   Erzeuge zusätzlich einen separaten Backend-Virtual-Key. Setze diesen Key als `OPENAI_API_KEY` in `backend/.env`; verwende den LiteLLM-Master-Key niemals in einem Client. Für RAG starte Qdrant mit:
   `docker compose --env-file infrastructure/docker/.env.ai-platform -f infrastructure/docker/docker-compose.yml --profile ai-platform up -d qdrant`
   Setze anschließend `RAG_ENABLED=true`, `QDRANT_URL=http://localhost:6333`, `AI_GATEWAY_PROVIDER=litellm`, `OPENAI_BASE_URL=http://localhost:4000/v1`, `OPENAI_MODEL=process-analysis`, `OPENAI_VISION_MODEL=process-vision` und `RAG_EMBEDDING_MODEL=process-embeddings` in `backend/.env`.
3. Erzeuge einen Least-Privilege-LiteLLM-Virtual-Key für OpenWebUI, setze ihn als `LITELLM_WEBUI_KEY` in der Environment-Datei und starte OpenWebUI:
   `docker compose --env-file infrastructure/docker/.env.ai-platform -f infrastructure/docker/docker-compose.yml --profile ai-platform up -d open-webui`
4. Für ein auf dem Host laufendes Backend setze `OPENAI_BASE_URL=http://localhost:4000/v1`, `OPENAI_MODEL=process-analysis` und `OPENAI_API_KEY` auf einen separaten LiteLLM-Virtual-Key. Mit `OPENWEBUI_URL=http://localhost:3000` kann der Portal-Link in Schritt 6 angezeigt werden.

Die LiteLLM-Konfiguration stellt die separaten Aliase `process-analysis`, `process-vision` und `process-embeddings` bereit. Das lokale Profil enthält PostgreSQL für LiteLLM-Virtual-Key-Verwaltung und Spend-Tracking sowie Qdrant für das optionale FlowPilot-RAG. Qdrant-, LiteLLM- und Open-WebUI-Ports sind nur an localhost gebunden. Erstelle über LiteLLMs `/key/generate` separate Least-Privilege-Virtual-Keys für das FlowPilot-Backend und OpenWebUI und erlaube jedem Client nur die drei benötigten Modellaliase. Für das Backend werden die oben beschriebenen Environment-Variablen gesetzt. Für OpenWebUI wird `LITELLM_WEBUI_KEY` auf den eigenen eingeschränkten Key gesetzt. OpenWebUI benötigt einen Login. Der LiteLLM-Master-Key und ein Admin-Gateway-Port dürfen niemals öffentlich exponiert werden. Für Production sollten diese Dienste auf privater Infrastruktur mit TLS, Authentifizierung, persistentem Speicher, Monitoring und Least-Privilege-Keys betrieben werden. Ein Render-Deployment benötigt separat bereitgestellte Services und Secrets; diese Repository-Änderung erstellt keine kostenpflichtigen Services und kopiert keine Secrets nach Render.

## Schritt 6: Integrationszentrale und optionaler Live-Webhook-Dispatch

Schritt 6 zeigt das konfigurierte KI-Modell-Gateway (direkter Provider oder LiteLLM), einen optionalen OpenWebUI-Portal-Link, die konfigurierte Webhook-Übergabe und einen Katalog zukünftiger Business-Connectoren. Microsoft 365, SAP/ERP und benutzerdefinierte REST-Connectoren pro Workspace werden als geplant angezeigt, nicht als funktionierende Live-Verbindungen. Die zugehörigen OAuth-Flows und die Speicherung kundeneigener Zugangsdaten sind noch nicht implementiert.

Der genehmigte Workflow wird zunächst weiterhin im Simulationsmodus abgeschlossen. Ein separater Schritt 6 kann die Struktur des genehmigten Workflows an einen vom Administrator konfigurierten HTTPS-Webhook übergeben. Dies ist eine Integrationsgrenze und kein integriertes CRM-, Ticketing-, E-Mail- oder Teams-System.

Live-Dispatch ist standardmäßig deaktiviert. Um ihn im Backend-Service zu aktivieren, konfiguriere:

- `WEBHOOK_EXECUTION_ENABLED=true`
- `WORKFLOW_WEBHOOK_URL=https://your-company.example/webhook`
- `WORKFLOW_WEBHOOK_BEARER_TOKEN` (empfohlen für geschützte Empfänger)
- `WORKFLOW_LIVE_EXECUTION_TOKEN` (erforderliches Operator-Bestätigungssecret; wird beim Dispatch in der UI eingegeben)
- `WORKFLOW_WEBHOOK_TIMEOUT_SECONDS=10` (optional)

Der Endpunkt wird ausschließlich serverseitig konfiguriert; Browser-Benutzer können das Ziel weder setzen noch ändern. HTTPS ist erforderlich, Zugangsdaten in URLs sowie lokale/interne Hostnamen oder IP-Adressen werden abgelehnt und Redirects werden nicht verfolgt. Das Frontend verlangt vor dem Dispatch das Operator-Bestätigungssecret sowie eine separate Bestätigungs-Checkbox. Das Operator-Secret wird serverseitig geprüft, niemals an den Empfänger weitergegeben und nach erfolgreichem Dispatch aus der UI entfernt. PR-Previews löschen die Webhook-Konfiguration zwangsweise und können niemals Live-Anfragen senden.

Der Webhook erhält einen Event-Namen, Execution-ID/-Namen, Workflow-Name/-Trigger und Metadaten der Schritte (IDs, Typen, Namen, Beschreibungen, Connectorname und Freigabeanforderung). Die ursprüngliche Prozessbeschreibung, Klärungsantworten, KI-Zugangsdaten und der Bearer-Token werden nicht übertragen. Der Empfänger sollte den Bearer-Token validieren, anhand von `execution.id` Duplikate erkennen und eigene Autorisierungs- und Geschäftsregeln anwenden.

Für jede Ausführung ist nur ein protokollierter Live-Dispatch-Versuch erlaubt. Ein Timeout wird als `unknown` markiert, da das empfangende System die Anfrage trotz fehlender Antwort verarbeitet haben könnte; automatische Wiederholungen werden blockiert, um doppelte Seiteneffekte zu vermeiden. Eine Nicht-2xx-Antwort wird als fehlgeschlagen protokolliert und muss anhand der Logs des Empfängers untersucht werden. Eine 2xx-Antwort bestätigt den Empfang, ist aber kein Beweis dafür, dass jede nachgelagerte Geschäftsaktion abgeschlossen wurde.

Der Live-Webhook-Endpunkt ist als `GET /api/executions/live-readiness` und `POST /api/executions/{id}/live` verfügbar. Der POST-Body benötigt `{"confirm_live_execution": true, "confirmation_token": "…"}`; das Bestätigungstoken wird gegen das Backend-Environment-Secret geprüft und niemals an den Empfänger weitergeleitet. Die Anwendung bleibt ein Portfolio-MVP. Authentifizierung und mandantenbezogene Datensätze sind optional; sie sollten erst aktiviert werden, nachdem Signing-Key und Bootstrap-Owner des Backends konfiguriert wurden. Live-Webhook-Ausführung ist bei aktiviertem authentifiziertem Workspace-Modus deaktiviert, bis Ziele und Zugangsdaten pro Workspace implementiert sind. Das empfangende System benötigt weiterhin eigene Idempotenz- und Autorisierungsmechanismen.

## Sicherheits- und Produktionsgrenzen

Der Action Dispatcher bleibt im Simulationsmodus. Eine Freigabe autorisiert die Demo-Ausführung, sendet aber keine E-Mail, veröffentlicht keine Teams-Nachricht, ruft keine HTTP-Endpunkte auf und verändert kein externes Geschäftssystem. Live-Connectoren müssen implementiert und separat konfiguriert werden, bevor solche Aktionen aktiviert werden können.

Session- und Usage-Endpunkte erzwingen bei aktivierter Authentifizierung die Tenant-Abgrenzung. Für einen produktiven Betrieb sind weiterhin eine verwaltete persistente Datenbank, Backups, Aufbewahrungs-/Löschregeln, Passwort-Wiederherstellung, MFA, Rate-Limiting, Integrationszugangsdaten pro Workspace und ein unabhängiges Security Review erforderlich, bevor sensible Geschäftsdaten mehrerer Kunden verarbeitet werden.

## Lokal ausführen

### Backend

```bash
cd backend
python -m venv .venv
# macOS / Linux: source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
cp .env.example .env  # Windows: copy .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

API-Dokumentation: http://localhost:8000/docs

### Frontend

```bash
cd frontend
npm install
npm start
```

Öffne http://localhost:4200.

### Tests

```bash
cd backend
pytest
```

## Deployment (Render)

Die Root-Datei `render.yaml` definiert das FastAPI-Backend und das statische Angular-Frontend. Die Production-Umgebung des Frontends verweist auf die bereitgestellte Backend-URL; die CORS-Allowlist des Backends enthält die URL des bereitgestellten Frontends.

Die aktuelle Render-Demo verwendet weiterhin SQLite auf dem flüchtigen Dateisystem des Web-Services und ist daher kein persistenter Production-Speicher. Das Backend wird inzwischen über Alembic migrationsgesteuert und unterstützt verwaltete PostgreSQL-URLs über psycopg v3. Der Render-Startbefehl führt vor dem Start von FastAPI `alembic upgrade head` aus.

Um auf PostgreSQL umzusteigen:
1. Stelle eine verwaltete PostgreSQL-Datenbank in der gewünschten Region bereit und konfiguriere deren private Connection-URL als Secret `DATABASE_URL` des Backend-Services (bevorzugt die interne URL).
2. Lass `PREVIEW_DATABASE_URL` leer, bis eine separate Preview-Datenbank existiert. Eine PR-Preview verweigert die Verwendung der Production-PostgreSQL-URL.
3. Deploye das Backend. Alembic erstellt das Schema, bevor FastAPI startet.
4. Vorhandene SQLite-Daten werden beim Wechsel von `DATABASE_URL` **nicht automatisch** übertragen. Exportiere/importiere die benötigten Datensätze und prüfe sie, bevor Produktiv-Traffic umgestellt wird.

Für lokales PostgreSQL stellt die Compose-Datei bereits eine Datenbank unter `127.0.0.1:5432` bereit. Starte sie mit `docker compose -f infrastructure/docker/docker-compose.yml up -d postgres`, setze anschließend eine private lokale `DATABASE_URL`, z. B. `postgresql+psycopg://app:app@localhost:5432/process_automation`, und führe `alembic upgrade head` aus `backend/` aus.

Die erste Alembic-Revision dient als Kompatibilitäts-Baseline: Sie verwendet SQLAlchemy-Metadaten mit `checkfirst`, damit vorhandene Demo-Tabellen nicht erneut erstellt werden, während eine frische PostgreSQL-Datenbank das vollständige aktuelle Schema erhält. Neue Schemaänderungen sollten als explizite Alembic-Revisionen hinzugefügt werden. Führe kein Downgrade gegen eine Datenbank aus, deren Daten du behalten musst.

## Projektstruktur

```text
backend/app/
  api/             HTTP-Routen und API-Router
  core/            Einstellungen, Datenbank, Logging, Security
  connectors/      Connector-Schnittstellen und Implementierungen
  dependencies/    FastAPI-Dependencies
  engine/          Analyzer-, Workflow- und Execution-Engine
  models/          SQLAlchemy-Persistenzmodelle
  schemas/         Pydantic Request-/Response-Schemas
  services/        Anwendungsorchestrierung und LLM-Provider
frontend/src/app/
  core/            Gemeinsamer API-Zugriff und API-Modelle
  features/        Prozess-, Workflow- und Execution-Features und Stores
  shared/          Wiederverwendbare UI-Komponenten
```
