# Агрегатор сајтова — Directus + PostgreSQL (MVP)

Овај пројекат поставља **Directus** као headless CMS изнад **PostgreSQL** базе, и даје јасан, корак‑по‑корак водич за изградњу платформе која агрегира најважнија дешавања, иницијативе, блокаде и ресурсе по секторима друштва (образовање, здравство, екологија, …). Циљ је да се постојећи, разбацани ресурси окупе на једном месту — **информативно и неутрално**, без политичког наратива.

---

## 0) Архitektура (преглед)

```
КОРИСНИК (frontend: Next.js/Vue/мобилни)
            │
            ▼ (REST/GraphQL, public only → published)
      +-------------+
      |   Directus  |  админ панел, улоге/дозволе, фајлови,
      |  (8055/tcp) |  Flows (модерација, cron), webhooks
      +-------------+
            │ (DB client = pg)
            ▼
      +-------------+
      | PostgreSQL  |  перзистенција, бекапи
      |  (5432/tcp) |
      +-------------+
```

---

## 1) Предуслови

- Инсталирани **Docker** и **Docker Compose**  
- Отворени портови **8055** (Directus) и **5432** (Postgres) локално или на серверу
- Опционо: домен + reverse proxy (Caddy/Nginx) за HTTPS

Структура директоријума (локално):

```
directus-stack/
├─ .env
├─ docker-compose.yml
├─ uploads/        # Directus upload-и (аутоматски ће се попунити)
└─ extensions/     # (опционо) custom Directus екстензије
```

---

## 2) .env (пример — подеси по свом)

> Напомена: **никад** не качи реалне лозинке/тајне у јавни Git. Уместо `.env` у репо стави `.env.example` без тајни.

```env
# PostgreSQL
POSTGRES_DB=directus
POSTGRES_USER=directus
POSTGRES_PASSWORD=super_secure_pg_pass

# Directus
DIRECTUS_KEY=super_secret_app_key
DIRECTUS_SECRET=another_super_secret
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=Admin#12345
DIRECTUS_PORT=8055

# Опционо
PROJECT_NAME=directus_stack
```

---

## 3) `docker-compose.yml` (Directus + PostgreSQL)

```yaml
version: "3.9"

services:
  db:
    image: postgres:16-alpine
    container_name: ${PROJECT_NAME}_db
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 10

  directus:
    image: directus/directus:latest
    container_name: ${PROJECT_NAME}_directus
    depends_on:
      db:
        condition: service_healthy
    environment:
      KEY: ${DIRECTUS_KEY}
      SECRET: ${DIRECTUS_SECRET}
      DB_CLIENT: "pg"
      DB_HOST: db
      DB_PORT: 5432
      DB_DATABASE: ${POSTGRES_DB}
      DB_USER: ${POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      ADMIN_EMAIL: ${ADMIN_EMAIL}
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      WEBSOCKETS_ENABLED: "true"
      # Опционо:
      # CORS_ENABLED: "true"
      # CORS_ORIGIN: "http://localhost:3000"
    ports:
      - "${DIRECTUS_PORT}:8055"
    volumes:
      - ./uploads:/directus/uploads
      - ./extensions:/directus/extensions

volumes:
  db_data:
```

Покретање:

```bash
docker compose up -d
```

Када контејнери постану „healthy“, отвори прегледач:  
`http://localhost:8055` (или `http://SERVER_IP:8055` ако је сервер).  
Пријава админа — користи `ADMIN_EMAIL` и `ADMIN_PASSWORD` из `.env`.

Здравље сервера (опционо):

```bash
curl http://localhost:8055/server/health
```

---

## 4) Модел података (колекције у Directus-у)

**Сектори** — `sectors`  
- `name` (string, required)  
- `slug` (string, unique)  
- `description` (text, optional)  
- `icon` (file, optional)

**Иницијативе** — `initiatives`  
- `title` (string, required)  
- `slug` (string, unique)  
- `summary` (text)  
- `sector` (relation → `sectors`)  
- `status` (enum: `active`, `paused`, `finished`)  
- `website` (string/url), `logo` (file)  
- `created_at`, `updated_at` (auto)

**Догађаји / блокаде** — `events`  
- `title`, `slug`, `description`  
- `sector` (rel → `sectors`)  
- `initiative` (rel → `initiatives`, optional)  
- `start_time` (datetime), `end_time` (datetime)  
- `location` (rel → `locations`), `geo` (point)  
- `status` (enum: `draft`, `verified`, `published`, `archived`)  
- `source` (rel → `sources`)  
- `photos` (files), `tags` (m2m → `tags`)  
- `verified` (bool), `verified_by` (rel → `users`), `verified_at` (datetime)

**Ресурси (алати/сајтови/репо/упутства)** — `resources`  
- `title`, `slug`, `type` (enum: `tool`, `site`, `repo`, `doc`, `guide`)  
- `summary`, `sector` (rel), `initiative` (rel, optional)  
- `link_url`, `mirror_url` (optional), `license`  
- `tags` (m2m), `source` (rel), `status` (enum попут `draft/published`)  

**Извори / provenance** — `sources`  
- `source_type` (enum: `rss`, `api`, `tweet`, `site`, `manual`)  
- `source_url` (url), `owner` (rel → `organizations`/`people`)  
- `captured_at` (datetime), `checksum` (string, unique for dedupe), `note`

**Организације / групе** — `organizations`  
- `name`, `slug`, `type` (enum: `ngo`, `student`, `media`, …)  
- `website`, `social` (json), `logo` (file)

**Локације** — `locations`  
- `name`, `address`, `city`, `region`, `country`, `geo` (point), `note`

**Тагови** — `tags`  
- `name`, `slug`, `color`

**Пријаве из јавности (инбокс)** — `submissions`  
- `kind` (enum: `event`, `resource`, `initiative`)  
- `payload` (json), `uploaded_files` (files)  
- `contact_email` (string), `status` (enum: `pending`, `rejected`, `approved`)  
- `review_note` (text)

> Напомена: Directus може аутоматски да креира m2m табеле; ако волиш експлицитно, додај `events_tags`, `resources_tags` као засебне колекције.

---

## 5) Улоге и дозволе

- **Admin**: потпун приступ (schema, roles, system settings).  
- **Editor**: CRUD над свим колекцијама, публикација/верификација.  
- **Curator**: обрада `submissions`, креирање/ажурирање `events/resources`, без schema/roles.  
- **Submitter (public‑auth)**: може `create` у `submissions` (само).  
- **Public (unauth)**: само `read` на `events/resources/initiatives` где `status = published`.

Пример Public filter (у Roles & Permissions → Public → Collections → `events`):  
```json
{ "status": { "_eq": "published" } }
```

---

## 6) Flows (модерација, cron, геокодирање)

**Flow A — Обрада пријава (`submissions`)**  
- **Trigger**: Item Create on `submissions`  
- **Steps**:
  1) Script: нормализација `payload`, направи `checksum = hash(title+time+url)` за dedupe  
  2) Decision: `kind=event` → `events` (draft); `kind=resource` → `resources` (draft)  
  3) Notify: Slack/Email „Нова пријава“  
  4) Set `submissions.status="pending"`

**Flow B — Verify & Publish (ручни тригер / дугме)**  
- Set `verified=true`, `verified_at=now`, `status="published"`; link `verified_by`

**Flow C — Healthcheck линкова (распоред)**  
- **Schedule**: сваких 6h  
- **Step**: HTTP HEAD/GET за `resources.link_url`/`sources.source_url`; ако 4xx/5xx → `broken=true`, Slack warn, fallback на `mirror_url`

**Flow D — Геокодирање (on create/update)**  
- Ако постоји локација без `geo` → позови геокодер (Nominatim/self‑host) → упиши `geo`

---

## 7) Увоз садржаја (агрегација)

Directus **не ради scraping** сам. За аутоматски увоз користи:
- **n8n** (но‑код): RSS/API → Function (normalize) → Directus (Create Item)  
- или **сопствени сервис** (Node.js/Python): скупља податке (RSS/API), dedup, нормализација, затим `POST /items/events|resources` у Directus.

Псеудо‑пример (Node.js, REST):

```js
import fetch from "node-fetch";

const DIRECTUS_URL = process.env.DIRECTUS_URL;
const TOKEN = process.env.DIRECTUS_TOKEN;

async function createEvent(e) {
  const res = await fetch(`${DIRECTUS_URL}/items/events`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${TOKEN}`
    },
    body: JSON.stringify({
      title: e.title,
      description: e.description,
      start_time: e.start_time,
      end_time: e.end_time,
      sector: e.sector_id,
      status: "draft",
      source: e.source_id,
      tags: e.tags || []
    })
  });
  if (!res.ok) throw new Error(`Directus error ${res.status}`);
  return res.json();
}
```

---

## 8) Фронтенд (public API пример)

**REST (public, само published):**

```http
GET /items/events?
  filter[status][_eq]=published&
  sort[]=-start_time&
  limit=20&
  fields=title,slug,start_time,location.name,sector.name
```

**GraphQL:**

```graphql
query Latest {
  events(
    filter: { status: { _eq: "published" } }
    sort: ["-start_time"]
    limit: 20
  ) {
    id
    title
    slug
    start_time
    location { name city }
    sector { name slug }
  }
}
```

**Next.js (app router) — fetch пример:**

```ts
async function fetchEvents() {
  const res = await fetch(
    `${process.env.NEXT_PUBLIC_DIRECTUS_URL}/items/events?` +
    new URLSearchParams({
      "filter[status][_eq]": "published",
      "sort[]": "-start_time",
      "limit": "20",
      "fields": "title,slug,start_time,location.name,sector.name"
    }),
    { next: { revalidate: 60 } } // ISR
  );
  const data = await res.json();
  return data.data;
}
```

**Map view:** користи `events.geo` (Leaflet/MapLibre); клик → детаљи + `evidence_url`/`source`.

---

## 9) Reverse proxy (опционо) — Caddyfile

```caddyfile
your-domain.example.com {
  encode zstd gzip
  reverse_proxy 127.0.0.1:8055
  header {
    Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    X-Frame-Options "SAMEORIGIN"
    X-Content-Type-Options "nosniff"
    Referrer-Policy "strict-origin-when-cross-origin"
  }
}
```

> За Nginx — слично: `proxy_pass http://127.0.0.1:8055;` + SSL (Let’s Encrypt).

---

## 10) Бекап и ажурирање

**PostgreSQL dump:**

```bash
docker exec -t ${PROJECT_NAME}_db pg_dump \
  -U ${POSTGRES_USER} ${POSTGRES_DB} | gzip > pg_backup_$(date +"%F_%H%M").sql.gz
```

**Directus upload-и:** архивирај `./uploads/`  
```bash
tar -czf uploads_$(date +"%F").tar.gz uploads/
```

**Update Directus-а:**

```bash
docker compose pull
docker compose up -d
```

---

## 11) Политике и неутралност

- **Фактографија изнад наратива**: текст ограничити на проверљиве чињенице.
- **Provenance обавезан**: сваки запис има `source` и/или `evidence_url`.
- **Reporting механизам**: јавни `POST` у `reports` за спорне ставке (једноставна колекција).
- **GDPR**: ако прикупљаш `contact_email` у `submissions`, додај „privacy notice“ и ограничења чувања.

---

## 12) MVP чеклиста

1. Подигни Docker stack (овде описан).  
2. Креирај колекције: `sectors`, `initiatives`, `events`, `resources`, `sources`, `locations`, `tags`, `organizations`, `submissions`.  
3. Подеси улоге: Public (read‑published), Submitter (create‑submissions), Curator, Editor.  
4. Направи Flow A (submissions → draft + нотификација).  
5. Унези 3–5 сектора, 10+ ресурса, 5 иницијатива (ручно за почетак).  
6. Направи public страницу (Next.js) за `/events`, `/resources`, `/submit`.  
7. Додај један n8n workflow (један RSS → `resources`/`events`).  
8. Укључи геокодирање (Flow D) за догађаје са адресом.  
9. Додај reverse proxy + HTTPS.  
10. Подеси бекапе (DB + uploads).

---

## 13) Следећи кораци (предлог)

- [ ] (а) Унеси секторе/тагове/иницијативе (seed).  
- [ ] (б) Направи public filter за `events/resources`.  
- [ ] (в) Креирај `submissions` форму на фронту (или Directus public form).  
- [ ] (г) Додај нотификације (Slack/Email) за нове пријаве.  
- [ ] (д) Спреми mini‑сервис за RSS → Directus (или n8n).  
- [ ] (ђ) Map view за `events.geo`.  
- [ ] (е) Документација за модераторе (једна страница у фронту).

---

## Лиценца / напомена

Овај README служи као технички шаблон за MVP. Прилагоди поља, називе и политику према реалним потребама. Чувај осетљиве податке ван репозиторијума (ENV/secret manager).

