# vants-faceit-webhook — Receptor de Webhooks FACEIT (`vants.cc/api/webhooks/faceit`)

Cloudflare Worker oficial de **VANTS GAMES** para recibir eventos en tiempo real desde **FACEIT App Studio**, guardarlos en **Cloudflare D1 (`vants-db`)** y publicarlos de forma deduplicada en **`vants-bus`** (`https://bus.vants.cc`).

<!-- ecosistema-vants:inicio -->
## Ecosistema VANTS

Estás en **`VANTSGAMES/VANTS-faceit-webhook`** (en rojo en el diagrama). Todos los productos se llaman **VANTS** o **VANTS GAMES**.

```mermaid
flowchart LR
  jug(["Jugadores"])
  subgraph PC["En el PC o el móvil"]
    desktop["VANTS PC · Windows<br/>VANTS-desktop"]
    clipper["VANTS Clipper<br/>VANTS-Clipper"]
    mobile["VANTS Android<br/>VANTSmobile"]
  end
  subgraph NUBE["Cloudflare"]
    web["vants.cc + int.vants.cc<br/>VANTSGames-web"]
    core["ai.vants.cc · gateway<br/>vantscore"]
    bot["Bot Discord · bot.vants.cc<br/>VANTS-Bus"]
    cloud["clips.vants.cc<br/>VANTScloud"]
    faceit["Webhook FACEIT<br/>VANTS-faceit-webhook"]
    bus[("vants-bus<br/>bus de eventos")]
    d1[("D1 vants-db")]
  end
  subgraph APARTE["Proyectos aparte"]
    studio["servicios.vants.cc<br/>VANTSstudio"]
    track["VANTS Track<br/>VANTStrack"]
  end
  releases["Descargas<br/>Vants-Releases"]
  store["Microsoft Store"]
  discord["Discord"]
  fit["FACEIT"]

  jug --> desktop & web & mobile & discord
  clipper -.->|va dentro del instalador| desktop
  desktop -->|tag vX.Y.Z| releases
  clipper -->|tag clipper-vX.Y.Z| releases
  releases -->|descarga y auto-actualización| desktop
  desktop -.->|paquete MSIX| store
  desktop -->|login, Shield, perfiles| web
  desktop & clipper -->|subir clips| cloud
  cloud --> web
  mobile --> web
  web --> d1
  web -->|consola IA| core
  core <--> bus
  bot <--> bus
  bot <--> discord
  fit --> faceit --> bus
  faceit --> d1

  classDef actual fill:#dc2626,stroke:#fff,color:#fff,stroke-width:2px
  class faceit actual
```

| Repositorio | Qué es | Dónde corre | Cómo se publica |
| --- | --- | --- | --- |
| [`VANTSGAMES/VANTSGames-web`](https://github.com/VANTSGAMES/VANTSGames-web) | Web oficial y API: torneos, perfiles, clips, VANTS Control | vants.cc · int.vants.cc (Workers `vants` y `vants-integraciones`) | Push a `main` → despliega vants.cc |
| [`VANTSGAMES/VANTS-desktop`](https://github.com/VANTSGAMES/VANTS-desktop) | VANTS PC: app de escritorio para Windows (Electron), incluye VANTS Clipper y VANTS Shield | PC del jugador (`VANTS.exe`) | Tag `vX.Y.Z` → instalador en Vants-Releases · MSIX a mano en Partner Center |
| [`VANTSGAMES/VANTS-Clipper`](https://github.com/VANTSGAMES/VANTS-Clipper) | VANTS Clipper: Instant Replay F8, clips y Shorts (Python) | PC del jugador, dentro de VANTS PC | Tag `vX.Y.Z` → `clipper-vX.Y.Z` en Vants-Releases |
| [`feispla/Vants-Releases`](https://github.com/feispla/Vants-Releases) | Descargas públicas: instaladores, `latest.yml` y checksums | GitHub Releases | Lo rellenan los workflows de VANTS-desktop y VANTS-Clipper |
| [`feispla/vantscore`](https://github.com/feispla/vantscore) | VANTS AI: consola multiagente y AI Gateway | ai.vants.cc · gateway.vants.cc | Push a `main` → despliega ai.vants.cc |
| [`VANTSGAMES/VANTS-Bus`](https://github.com/VANTSGAMES/VANTS-Bus) | Bot de Discord `vantsbot` conectado al bus de eventos | bot.vants.cc | Push a `main` → Cloudflare Workers Builds |
| [`feispla/VANTScloud`](https://github.com/feispla/VANTScloud) | Almacén de clips de VANTS PC y Clipper | clips.vants.cc (`vants-clipper-cloud`) | Push a `main` que toque `src/` → despliega |
| **[`VANTSGAMES/VANTS-faceit-webhook`](https://github.com/VANTSGAMES/VANTS-faceit-webhook)** | Recibe los webhooks de FACEIT y los pasa al bus | vants.cc/api/webhooks/faceit | Push a `main` → despliega |
| [`feispla/VANTSmobile`](https://github.com/feispla/VANTSmobile) | VANTS Android nativa (Kotlin + Compose) | Móvil Android (`com.vants.app`) | CI de GitHub genera el APK |
| [`feispla/VANTSstudio`](https://github.com/feispla/VANTSstudio) | Web de servicios (creación web, soporte, asistente 24/7) | servicios.vants.cc (`vants-servicios`) | `npm run deploy` a mano |
| [`feispla/VANTStrack`](https://github.com/feispla/VANTStrack) | VANTS Track: prototipo de tracker y perfil del jugador | Local (`node server.js`) | Sin despliegue automático |

**Nombres antiguos.** GitHub redirige los nombres viejos, pero usa siempre el actual:

| Antes | Ahora |
| --- | --- |
| `VANTSGAMES/banter`, «Banter» | `VANTSGAMES/VANTS-desktop` · **VANTS PC** |
| `VANTSGAMES/VANTSbot-cf`, `VANTSGAMES/vants-bus` | `VANTSGAMES/VANTS-Bus` (Worker `vantsbot`) |
| `feispla/App-Android` | `feispla/VANTSmobile` |
| `feispla/Clipper-Releases` | `feispla/VANTScloud` (los instaladores de Clipper están en `feispla/Vants-Releases`) |
| `feispla/VANTS-servicios` | `feispla/VANTSstudio` |
| WinGet `VANTSGAMES.Banter` | WinGet `VANTSGAMES.VANTS` |
<!-- ecosistema-vants:fin -->

---

## Rutas

| Ruta | Método | Descripción |
| --- | --- | --- |
| `/api/webhooks/faceit` | `POST` | Valida `FACEIT_WEBHOOK_SECRET` con comparación **timing-safe** (`node:crypto`), inserta el evento en `faceit_webhook_events` (D1) y publica al `vants-bus` en segundo plano (`ctx.waitUntil`). |
| `/api/webhooks/faceit` | `GET` / `HEAD` | Sondeo de disponibilidad (`200 OK`). |
| `/healthz` | `GET` | Estado del servicio y configuración del bus. |

---

## Bindings y configuración (`wrangler.jsonc`)

- **D1:** `DB` → `vants-db` (`11e5d82c-307b-44ba-9682-501d8df593d3`)
- **Service Binding:** `VANTS_BUS_SERVICE` → `vants-bus` *(transporte interno sin error 1042; fallback `https://bus.vants.cc`)*
- **Runtime:** `compatibility_flags = ["nodejs_compat"]`
- **Secretos (`wrangler secret put`):**
  - `FACEIT_WEBHOOK_SECRET`
  - `VANTS_BUS_SECRET`

---

## Flujo en el ecosistema VANTS

1. FACEIT envía eventos (`match_status_ready`, `match_status_finished`, `match_status_cancelled`, etc.) a `https://vants.cc/api/webhooks/faceit`.
2. El Worker persiste en `faceit_webhook_events` (leído por `vants-integraciones` en `https://int.vants.cc` para estado *"en partida"*, notificaciones y resultados).
3. En paralelo, [`src/vants-bus-faceit.js`](./src/vants-bus-faceit.js) deduplica en `vants_bus_dedup` y publica el evento normalizado al **`vants-bus`** (`https://bus.vants.cc`), consumido por **`vantsbot`** (`https://bot.vants.cc`) y los agentes de VANTS.

---

## Verificación

```bash
node --check src/index.js
node --check src/vants-bus-faceit.js
node --check monitor/monitor.js
```
