# Oracle VM: mi fut rajta, és hogyan kerül mellé a céges weboldal

Közös jegyzet a NEXUS dashboard és a céges weboldal session-jeinek (embereknek és agenteknek is).
**Bárki írhat bele.** Ha valamit módosítasz a VM-en, a végén lévő **Napló** részbe írj egy sort
(dátum, ki, mit). Ha valami itt elavult, javítsd, ne csak alá írd.

> Titkok (tunnel token, jelszavak, API kulcsok, e-mail címek, SSH kulcsok) **soha** ne kerüljenek ebbe a fájlba,
> se semmilyen repóba. Ezek csak a VM-en, a `.env` fájlokban vannak.

---

## 1. A VM

| | |
|---|---|
| Szolgáltató | Oracle Cloud (OCI), Ampere A1 **ARM64** (aarch64) |
| Méret | **4 OCPU, 23 GB RAM** (átméretezve az Always Free keretből) |
| OS | Ubuntu (a `scripts/vm-setup.sh` erre készült) |
| Docker | Docker Engine + `docker compose` plugin (a `get.docker.com` scriptből) |
| Belépés | SSH a tulajdonos saját gépéről (a privát kulcs csak az ő eszközén van) |
| Nyitott portok | **Nincs szükség rá.** Minden forgalom a Cloudflare Tunnelen jön be (kifelé induló kapcsolat). |

Fontos az ARM: csak olyan Docker image használható, aminek van `linux/arm64` változata
(a hivatalos `nginx`, `caddy`, `node`, `postgres`, `wordpress`, `mariadb` image-eknek van).
Ha valamit buildelünk, az a VM-en, natívan ARM-ra épül.

## 2. Ami most fut rajta: NEXUS dashboard

- Repó: `kazemester/dashboard`, a VM-en a `~/dashboard` mappában. Jelenleg a
  `claude/affectionate-fermat-dhn2qv` ágat követi.
- Compose projekt neve: `dashboard` (a mappa nevéből), így a hálózat neve: **`dashboard_default`**.
- Szolgáltatások (`~/dashboard/docker-compose.yml`):
  - `app`: Node 22 + Express + React build, a 3000-es porton. Kívülről csak a tunnelen érhető el.
  - `db`: PostgreSQL 16, a **`nexus-db`** volume-ban (a tényleges neve `dashboard_nexus-db`). **Ez az élő adat.**
  - `cloudflared`: a Cloudflare Tunnel (`tunnel` profil). Távolról kezelt tunnel: az útvonalakat
    a Cloudflare felületén kell beállítani, nem fájlban. A token a `~/dashboard/.env`-ben van (`TUNNEL_TOKEN`).
  - Ollama a helyi AI-hoz (modell: `qwen2.5:7b`). Vagy a compose `ollama` profilja, vagy közvetlenül
    a hoston fut; `docker ps` megmutatja, melyik.
  - `caddy` (`public` profil): **nincs használatban**, mert a tunnel miatt nem kell.
- Indítás és frissítés: `cd ~/dashboard && git pull && docker compose up -d --build`
  (a `.env`-ben a `COMPOSE_PROFILES` mondja meg, mely profilok induljanak).
- Mentés: `scripts/db-backup.sh` → `nexus-backup.sql`; visszaállítás: `scripts/db-restore.sh <fájl>`.
- Erőforrás: az `app` és a `db` együtt ~0,5–1 GB RAM. Az Ollama a 7B-s modellel ~5–6 GB-ot foglal,
  és válaszadás közben mind a 4 magot használja.

**Amit tilos a VM-en:** `docker compose down -v`, `docker volume prune`, `docker system prune --volumes`.
Ezek törölnék a dashboard adatbázisát.

## 3. Domain és Cloudflare

- Domain: **tinyaiapp.com**. A regisztrátor a GoDaddy, a DNS-t viszont a Cloudflare kezeli
  (a névszerverek Cloudflare-re mutatnak).
- `dash.tinyaiapp.com` → a tunnel *Public hostname* (új felületen: *Published application routes*)
  beállítása szerint **HTTP `app:3000`**. Előtte **Cloudflare Access** áll: csak a tulajdonos léphet be,
  e-mailben kapott egyszeri kóddal.
- `tinyaiapp.com` és `www.tinyaiapp.com`: jelenleg egy **GoDaddy Airo „Launching Soon” mintaoldal**.
  A domain Cloudflare-re költözésekor átkerültek a GoDaddy-s A/CNAME rekordok. **Ide jöhet a céges oldal.**
- Ingyenes Cloudflare csomag: van HTTPS, CDN cache, Redirect Rules és Cache Rules.

## 4. Terv: a céges weboldal a dashboard mellé

### Elv
- Külön repó és külön mappa a VM-en (`~/website`), saját `docker-compose.yml`-lel.
  **Ne a dashboard compose-ába kerüljön**, hogy egymástól függetlenül lehessen frissíteni és leállítani.
- A weboldal konténere **rácsatlakozik a `dashboard_default` hálózatra**. Így a már futó `cloudflared`
  eléri név szerint, és **nem kell második tunnel, sem nyitott port**.
- A nyilvános oldal elé **nem kell Access**: az Access alkalmazás csak a `dash.` aldomainre szól.
  Ezt ellenőrizni kell, hogy a gyökérdomainre ne legyen véletlenül wildcard Access szabály.

### A weboldal típusa szerint
Válaszd ki, és írd be a Naplóba, melyik lett:

| Típus | Konténer | RAM | Megjegyzés |
|---|---|---|---|
| **Statikus** (HTML, vagy Astro/Next export/Hugo build) | `nginx:alpine` vagy `caddy:2-alpine` | ~10–20 MB | A legegyszerűbb, a leggyorsabb és a legbiztonságosabb. A Cloudflare cache-eli. |
| **Node app** (Next.js SSR, Express) | saját `Dockerfile` (`node:22-alpine`) | 100–300 MB | Kell, ha szerveroldali logika van (pl. űrlap API). |
| **WordPress** | `wordpress` + `mariadb` | 300–600 MB | Csak ha nem fejlesztő szerkeszti. Saját adatbázis-volume, saját mentés, rendszeres frissítés kell. |

Kapcsolati űrlap statikus oldalnál: vagy egy pici Node végpont ugyanebben a compose-ban, vagy külső
szolgáltatás (pl. Formspree vagy Cloudflare Worker). **A dashboard API-ját ne tegyük ki nyilvánosan
erre a célra.**

### Minta `~/website/docker-compose.yml` (statikus oldal)
```yaml
services:
  web:
    image: nginx:1.27-alpine
    restart: unless-stopped
    volumes:
      - ./dist:/usr/share/nginx/html:ro      # a buildelt oldal
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      default: {}
      dashboard:
        aliases: [company-web]              # ezen a néven éri el a cloudflared
    mem_limit: 128m

networks:
  dashboard:
    name: dashboard_default
    external: true
```
Saját build esetén az `image` helyett `build: .` legyen, és egy több lépcsős (multi-stage) Dockerfile
buildeljen, majd nginx szolgálja ki az eredményt. Node appnál a belső port pl. 3000, és az útvonal is
`company-web:3000`.

Az alias legyen egyedi (`company-web`), mert a `dashboard_default` hálózaton már van `app` és `db` nevű szolgáltatás.

### Lépések
1. **Repó:** a céges oldal kódja saját GitHub repóban. A VM-en: `git clone … ~/website`.
2. **Indítás:** `cd ~/website && docker compose up -d --build` (a dashboardnak már futnia kell,
   különben a `dashboard_default` hálózat nem létezik).
3. **Ellenőrzés a VM-en:**
   `docker run --rm --network dashboard_default curlimages/curl -sI http://company-web` → `200 OK`.
4. **Régi DNS rekordok törlése:** Cloudflare → tinyaiapp.com → **DNS**: töröld a `tinyaiapp.com` (@) és
   a `www` GoDaddy-s A/CNAME rekordjait. A tunnel csak akkor tudja létrehozni a saját CNAME-jét,
   ha nincs ütköző rekord. Az MX/TXT (e-mail) rekordokhoz **ne nyúlj**.
5. **Tunnel útvonalak:** Zero Trust → Networks → Tunnels → a meglévő tunnel → Public hostname / Published
   application routes → **Add**:
   - (üres subdomain) `tinyaiapp.com` → HTTP → `company-web:80`
   - `www` . `tinyaiapp.com` → HTTP → `company-web:80`, vagy inkább egy Redirect Rule: `www` → gyökér (301).
6. **GoDaddy oldalon:** a GoDaddy fiókban a Websites / Airo oldal kikapcsolása (fizetős próbát ne hagyjunk futni).
7. **Ellenőrzés kívülről:** `https://tinyaiapp.com` belépés nélkül betölt, a `https://dash.tinyaiapp.com`
   pedig továbbra is az Access belépést kéri.
8. **Cache (nem kötelező):** Cloudflare Cache Rule a statikus fájlokra, pl. `*.css|*.js|képek`, Edge TTL 1 nap.

### Frissítés
Kézzel, ugyanúgy, mint a dashboardnál: `cd ~/website && git pull && docker compose up -d --build`.
A tulajdonos most **nem kér** automatikus deployt (Coolify-t sem, időzített `git pull`-t sem).

### Visszaállás, ha baj van
`cd ~/website && docker compose down` (volume törlés nélkül). Ezután töröld a tunnel két új útvonalát.
A dashboardot ez nem érinti.

## 5. Nyitott kérdések (a céges oldal session-je töltse ki)
- [x] Milyen technológiában készül az oldal (statikus / Node / WordPress)? Hol a repója?
  → **Statikus** (Vite + React build, `nginx:1.27-alpine`). Repó: `Kazemester/perioddesign`,
  ág: `claude/period-hu-react-migration-pipkq3`. Telepítési leírás: `deploy/README.md` abban a repóban.
- [ ] Van-e kapcsolati űrlap, és hova menjenek a levelek?
  → Az oldalon van űrlap, de **még nem küld semmit** (nincs háttérszolgáltatás, nincs valós e-mail cím). Nyitott.
- [ ] `www` → gyökér átirányítás, vagy fordítva?
  → Nyitott. Javaslat: Redirect Rule, `www` → gyökér (301).
- [ ] Kell-e analitika (pl. Cloudflare Web Analytics: süti nélküli, ingyenes)?
  → Nyitott. A mostani telepítésben nincs analitika.
- [ ] Melyik domainre kerül az éles céges oldal? A fenti terv a `tinyaiapp.com` gyökeret jelöli ki, a Period Design
  valódi címe viszont a `period.hu` (jelenleg Wix). Kell canonical-/átirányítás-terv, mielőtt a keresők két címet látnak.

## 6. Napló
Formátum: `ÉÉÉÉ-HH-NN — ki (session) — mit`

- 2026-12-14 — dashboard session — Megírtam ezt a jegyzetet. A céges oldal még nincs fent; a tinyaiapp.com a GoDaddy mintaoldalát mutatja.
- 2026-12-14 — céges weboldal session (perioddesign) — Típus: **statikus** (Vite + React build → nginx). Elkészült a telepítőcsomag a `Kazemester/perioddesign` repóban (ág: `claude/period-hu-react-migration-pipkq3`, commit `95331e5`): `Dockerfile`, `docker-compose.yml` (alias `company-web`, hálózat `dashboard_default`), `deploy/nginx.conf`, `deploy/README.md`. Helyben tesztelve (x86_64, a `dashboard_default` hálózatot szimulálva): a 3. lépés ellenőrzése `200 OK`, SPA-útvonalak, cache és fejlécek rendben. **A VM-en, a Cloudflare-en és a GoDaddy-n nem módosítottam semmit**, a dashboardot sem. Még nincs `~/website`, nincs tunnel-útvonal, a DNS rekordok érintetlenek, a tinyaiapp.com továbbra is a mintaoldalt mutatja. ARM64-en még nem próbáltam. Hátralévő lépések a VM-en, Cloudflare-en és GoDaddy-n: `deploy/README.md`. Az 5. szakaszban frissítettem a nyitott kérdéseket.
