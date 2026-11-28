<div align="center">

# ☁️ CloudNova

**3-Tier-Produktkatalog für Cloud-Dienste – containerisiert mit Docker Compose**

Nginx · Node.js / Express · PostgreSQL 16

![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_24-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)

*Schulprojekt M346 – Cloudlösungen konzipieren und realisieren*

</div>

---

## Inhalt

- [Überblick](#überblick)
- [Architektur](#architektur)
- [Schnellstart (Variante A: ein Host)](#schnellstart-variante-a-ein-host)
- [Variante B: drei PCs über Tailscale](#variante-b-drei-pcs-über-tailscale)
- [REST-API](#rest-api)
- [Sicherheit](#sicherheit)
- [Skalierung](#skalierung)
- [Smoke-Test](#smoke-test)
- [Projektstruktur](#projektstruktur)
- [Konfiguration](#konfiguration)

---

## Überblick

CloudNova ist ein fiktiver Schweizer Cloud-Anbieter. Die Anwendung zeigt den Produktkatalog (Compute, Storage, Datenbank, Netzwerk, Sicherheit, Betrieb) mit **Volltextsuche** und **Kategorie-Filter**.

Im Mittelpunkt steht nicht die Web-App selbst, sondern ein sauberer, abgesicherter Betrieb in Containern:

| | |
|---|---|
| 🧱 **Drei getrennte Tiers** | Frontend, Backend und Datenbank laufen in eigenen Containern und Netzen |
| 🔒 **Least Privilege** | Nicht-Root-Container, `cap_drop: ALL`, read-only Dateisystem, App-DB-User darf nur `SELECT` |
| 🌐 **Datenbank unsichtbar** | Kein Host-Port, eigenes `internal`-Netz ohne Internetzugang |
| ❤️ **Healthchecks überall** | Start-Reihenfolge über `service_healthy`, eigener Nginx- und API-Health-Endpunkt |
| 📈 **Skalierbar** | `--scale backend=3` mit Round-Robin über den Docker-DNS |
| 🖥️ **Verteilbar** | Variante B verteilt die drei Tiers auf drei PCs, verbunden über Tailscale |
| ✅ **Automatisch geprüft** | Smoke-Test mit über 25 Checks für Funktion und Sicherheit |

---

## Architektur

```mermaid
flowchart LR
    U([🧑 Browser]) -->|HTTP :8080| F

    subgraph frontend_net [frontend_net]
        F[Tier 1<br/><b>Nginx</b><br/>statische Seite + Reverse Proxy]
        B[Tier 2<br/><b>Node.js / Express</b><br/>REST-API]
    end

    subgraph database_net [database_net · internal]
        D[(Tier 3<br/><b>PostgreSQL 16</b><br/>Volume db_data)]
    end

    F -->|/api/ → :3000| B
    B -->|:5432 · nur SELECT| D
```

- **Frontend (Nginx)** liefert HTML/CSS/JS aus und leitet `/api/` an das Backend weiter. Als einziger Dienst hat er einen Host-Port.
- **Backend (Express)** hängt in beiden Netzen und ist der einzige Weg zur Datenbank.
- **Datenbank (PostgreSQL)** hängt nur im internen Netz. Schema und Beispieldaten werden beim ersten Start aus `database/init/` geladen und bleiben danach im Volume erhalten.

---

## Schnellstart (Variante A: ein Host)

**Voraussetzungen:** Docker Desktop bzw. Docker Engine mit Compose v2.

```bash
# 1. Repository klonen
git clone https://github.com/Giankp007/cloudnova.git
cd cloudnova

# 2. Umgebungsdatei anlegen und Passwörter ersetzen
cp .env.example .env
#    z. B. mit: openssl rand -hex 16

# 3. Stack bauen und starten
docker compose up -d --build

# 4. Status prüfen (alle drei Dienste sollten "healthy" sein)
docker compose ps
```

Danach läuft der Katalog unter **http://127.0.0.1:8080**.

<details>
<summary><b>Stoppen und aufräumen</b></summary>

```bash
docker compose stop          # anhalten, Daten bleiben
docker compose down          # Container entfernen, Volume bleibt
docker compose down -v       # ⚠️ löscht auch die Datenbank (Volume db_data)
```

</details>

---

## Variante B: drei PCs über Tailscale

Jeder Tier läuft auf einem eigenen Rechner. Die Verbindung läuft über das private [Tailscale](https://tailscale.com)-Overlay-Netz. Die Ports werden **nur an die Tailscale-IP** des jeweiligen PCs gebunden, nie an `0.0.0.0`.

```mermaid
flowchart LR
    F[Frontend-PC<br/>Nginx<br/><code>100.z.z.z:8080</code>] -->|HTTP über Tailscale| B[Backend-PC<br/>Express<br/><code>100.y.y.y:3000</code>]
    B -->|PostgreSQL über Tailscale| D[(Datenbank-PC<br/>PostgreSQL 16<br/><code>100.x.x.x:5432</code>)]
```

> Die IPs oben sind **Platzhalter**. Die eigene Tailscale-IP zeigt `tailscale ip -4`.

**1. Auf jedem PC:** Vorlage kopieren und die Werte für diesen PC eintragen.

```bash
cp deploy/.env.example deploy/.env
```

| PC | benötigte Werte in `deploy/.env` | Start |
|---|---|---|
| 🗄️ Datenbank | `POSTGRES_*`, `APP_DB_*`, `DB_BIND` | `docker compose --env-file deploy/.env -f deploy/compose.db.yml up -d` |
| ⚙️ Backend | `POSTGRES_DB`, `APP_DB_*`, `DB_HOST`, `BACKEND_BIND` | `docker compose --env-file deploy/.env -f deploy/compose.backend.yml up -d --build` |
| 🖥️ Frontend | `BACKEND_HOST`, `FRONTEND_BIND`, `FRONTEND_PORT` | `docker compose --env-file deploy/.env -f deploy/compose.frontend.yml up -d --build` |

**Beispiel** (`deploy/.env`, nur Platzhalter):

```dotenv
DB_BIND=100.x.x.x          # Tailscale-IP des Datenbank-PCs
DB_HOST=100.x.x.x          # gleiche IP: das Backend verbindet sich dorthin
BACKEND_BIND=100.y.y.y     # Tailscale-IP des Backend-PCs
BACKEND_HOST=100.y.y.y     # gleiche IP: Nginx leitet dorthin weiter
FRONTEND_BIND=100.z.z.z    # Tailscale-IP des Frontend-PCs
FRONTEND_PORT=8080
```

**2. Zugriff einschränken:** In der Tailscale-ACL (bzw. Windows-Firewall) nur den Backend-PC auf TCP `5432` und nur den Frontend-PC auf TCP `3000` zulassen.

> ⚠️ `APP_DB_PASSWORD` muss auf Datenbank- und Backend-PC gleich sein. Passwörter nie ins Git oder in einen Chat, sondern direkt weitergeben, z. B. über einen Passwortmanager.

Die ausführliche Anleitung für den Datenbank-PC inkl. Fehlerbehebung steht in [`docs/DATENBANK-TAILSCALE.md`](docs/DATENBANK-TAILSCALE.md).

---

## REST-API

Alle Endpunkte sind über Nginx unter `/api/` erreichbar und liefern JSON.

| Methode | Pfad | Beschreibung |
|---|---|---|
| `GET` | `/api/health` | Zustand des Backends inkl. DB-Verbindung (`200` ok / `503` degraded) |
| `GET` | `/api/products` | Alle Produkte, sortiert nach Kategorie und Name |
| `GET` | `/api/products?search=postgres` | Suche in Name, Beschreibung und Kategorie (max. 100 Zeichen) |
| `GET` | `/api/products?category=Storage` | Filter nach Kategorie |
| `GET` | `/api/products/categories` | Liste aller Kategorien |
| `GET` | `/api/products/:id` | Einzelnes Produkt (`400` bei ungültiger ID, `404` wenn unbekannt) |

<details>
<summary><b>Beispielantwort</b> <code>GET /api/products/7</code></summary>

```json
{
  "id": 7,
  "name": "Nova Managed Postgres",
  "description": "Verwaltete PostgreSQL-16-Datenbank mit automatischen Updates und Point-in-Time-Recovery.",
  "price": 59.9,
  "category": "Datenbank",
  "created_at": "2026-01-01T00:00:00.000Z"
}
```

</details>

Jede Antwort trägt den Header `X-Served-By` mit dem Hostnamen der Backend-Instanz. Damit sieht man beim Skalieren, welcher Container geantwortet hat.

---

## Sicherheit

<table>
<tr><th>Ebene</th><th>Massnahme</th></tr>
<tr><td>🐳 Container</td><td>Nicht-Root-User (<code>node</code>, <code>nginx-unprivileged</code>), <code>cap_drop: ALL</code>, <code>no-new-privileges</code>, <code>read_only</code>-Root-Dateisystem, <code>pids_limit</code> und <code>mem_limit</code></td></tr>
<tr><td>🌐 Netzwerk</td><td>Datenbank ohne Host-Port im <code>internal</code>-Netz; Frontend kann die DB nicht einmal auflösen; Host-Port standardmässig nur an <code>127.0.0.1</code></td></tr>
<tr><td>🗄️ Datenbank</td><td>Eigener App-User mit ausschliesslich <code>SELECT</code>-Recht; Admin-User nur für die Initialisierung</td></tr>
<tr><td>⚙️ Backend</td><td>Parametrisierte SQL-Abfragen, maskierte LIKE-Platzhalter (<code>%</code>, <code>_</code>), Eingabelängen begrenzt, keine internen Fehlerdetails nach aussen, sauberes Herunterfahren bei <code>SIGTERM</code></td></tr>
<tr><td>🖥️ Frontend</td><td>Content-Security-Policy, <code>X-Frame-Options: DENY</code>, <code>nosniff</code>, <code>no-referrer</code>, <code>server_tokens off</code>; Ausgabe per <code>textContent</code> statt <code>innerHTML</code></td></tr>
<tr><td>🔑 Secrets</td><td>Alle Zugangsdaten nur aus <code>.env</code> (git-ignoriert); im Repo liegen ausschliesslich Vorlagen mit Platzhaltern</td></tr>
</table>

---

## Skalierung

Weil das Backend weder `container_name` noch Host-Port hat, lässt es sich direkt hochskalieren:

```bash
docker compose up -d --scale backend=3
```

Nginx fragt den Docker-DNS (`127.0.0.11`) zur Laufzeit ab und verteilt die Anfragen per Round-Robin. Im Frontend zeigt ein Badge, welche Instanz die Daten geliefert hat.

---

## Smoke-Test

Das Skript prüft den laufenden Stack (Variante A) automatisch: Healthchecks, Seiten, API, Suche, Fehlercodes, SQL-Injection-Versuch, Netzwerk-Isolation und Rechte des App-Users.

```bash
bash scripts/smoke-test.sh
```

```text
== Container & Healthchecks ==
  [OK]   Service database ist healthy (healthy)
  ...
== Datenbank & Sicherheit ==
  [OK]   App-Benutzer darf NICHT löschen (Least Privilege)
  [OK]   Frontend kann die Datenbank NICHT auflösen/erreichen

Ergebnis: 28 bestanden, 0 fehlgeschlagen
```

Läuft unter Git Bash (Windows), Linux und macOS.

---

## Projektstruktur

```text
cloudnova/
├── docker-compose.yml          # Variante A: kompletter Stack auf einem Host
├── docker-compose.backend.yml  # nur Backend, gegen eine bestehende Datenbank
├── .env.example                # Vorlage für .env (Variante A)
├── frontend/                   # Tier 1: Nginx
│   ├── Dockerfile
│   ├── nginx.conf.template     # Reverse Proxy, Security-Header (BACKEND_UPSTREAM per envsubst)
│   ├── index.html
│   ├── css/styles.css
│   └── js/app.js
├── backend/                    # Tier 2: Node.js / Express
│   ├── Dockerfile              # Multi-Stage, läuft als User "node"
│   └── src/
│       ├── server.js
│       ├── db.js               # Connection-Pool, Werte aus Umgebungsvariablen
│       └── routes/{health,products}.js
├── database/init/              # Tier 3: nur beim ersten Start
│   ├── 01-init.sql             # Schema + 13 Beispielprodukte
│   └── 02-app-user.sh          # App-User mit nur SELECT
├── deploy/                     # Variante B: drei PCs über Tailscale
│   ├── compose.db.yml
│   ├── compose.backend.yml
│   ├── compose.frontend.yml
│   └── .env.example
├── docs/DATENBANK-TAILSCALE.md
└── scripts/smoke-test.sh
```

---

## Konfiguration

Variablen in `.env` (Vorlage: [`.env.example`](.env.example)):

| Variable | Standard | Bedeutung |
|---|---|---|
| `POSTGRES_DB` | `cloudnova` | Name der Datenbank |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | `cloudnova_admin` / – | Admin-Konto, nur für die Initialisierung |
| `APP_DB_USER` / `APP_DB_PASSWORD` | `cloudnova_app` / – | eingeschränktes Konto des Backends (nur `SELECT`) |
| `FRONTEND_BIND` | `127.0.0.1` | Host-Adresse des Frontends: `127.0.0.1` = nur lokal, `100.x.x.x` = eigene Tailscale-IP |
| `FRONTEND_PORT` | `8080` | Host-Port des Frontends |

> Fehlt ein Pflichtwert, bricht `docker compose` mit einer klaren Meldung ab (z. B. `POSTGRES_DB fehlt in .env`).

---

<div align="center">

Preise im Katalog in CHF pro Monat, exkl. MwSt. – alle Produkte sind fiktiv.

</div>
