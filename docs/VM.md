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
  A domain Cloudflare-re költözésekor átkerültek a GoDaddy-s A/CNAME rekordok. A céges oldal **nem ide** kerül
  (lásd lent: `period.hu`). Hogy mi legyen a `tinyaiapp.com` gyökerével, az külön, nyitott döntés (5. szakasz).
- **`period.hu`** (a céges oldal éles címe, a Period Design weboldala): a regisztrátor a **silicium.eu**, a DNS-t
  jelenleg a **Wix** kezeli (`ns0.wixdns.net`, `ns1.wixdns.net`), a levelezés a **Sigmanetnél** van
  (MX: `mail.sigmanet.hu`), a mostani oldal a Wixen fut. DNSSEC nincs. A tunnelhez a DNS-t a Cloudflare-hez kell vinni,
  a levelezési rekordokat közben pontosan át kell másolni. A teljes terv a `Kazemester/perioddesign` repóban:
  `deploy/period-hu-dns.md`. **Még nincs végrehajtva.**
- Ingyenes Cloudflare csomag: van HTTPS, CDN cache, Redirect Rules és Cache Rules.

## 4. Terv: a céges weboldal a dashboard mellé

### Elv
- Külön repó és külön mappa a VM-en (`~/website`), saját `docker-compose.yml`-lel.
  **Ne a dashboard compose-ába kerüljön**, hogy egymástól függetlenül lehessen frissíteni és leállítani.
- **Döntés (2026-12-14): külön tunnel a céges oldalnak.** Saját `cloudflared` szolgáltatás a `~/website`
  compose-ában, a token a `~/website/.env`-ben (nem repóba). A két rendszernek nincs közös hálózata, tunnelje és
  életciklusa, a `dashboard_default` hálózatra nincs szükség. Oka: a tinyaiapp leállhat vagy másik VM-re költözhet,
  az oldalnak ettől függetlenül kell működnie, és másik VM-re is átvihetőnek kell lennie.
- **Jelenleg a perioddesign repóban lévő csomag még az átmeneti, statikus változat**, amely a `dashboard_default`
  hálózatra csatlakozik. Ez az új alkalmazás elkészültekor lecserélődik (Next.js, saját PostgreSQL, saját tunnel).
  A terv: `Kazemester/perioddesign` → `docs/TERVEZET.md`. A VM-en a céges oldal **még nem fut**.
- Az **éles oldal elé** (`period.hu`) **nem kell Access**, a **próba-aldomain elé viszont igen**. Ellenőrizni kell,
  hogy az Access alkalmazások csak a `dash.` és a próba-aldomainre szólnak, wildcard szabály nélkül.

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

A tényleges, helyben kipróbált csomag (`Dockerfile`, `docker-compose.yml`, `deploy/nginx.conf`, `deploy/README.md`)
a `Kazemester/perioddesign` repóban van, a fenti minta ennek az egyszerűsített változata.

### Lépések
1. **Repó:** a céges oldal kódja saját GitHub repóban. A VM-en: `git clone … ~/website`.
2. **Indítás:** `cd ~/website && docker compose up -d --build` (a dashboardnak már futnia kell,
   különben a `dashboard_default` hálózat nem létezik).
3. **Ellenőrzés a VM-en:**
   `docker run --rm --network dashboard_default curlimages/curl -sI http://company-web` → `200 OK`.
4. **Próba-aldomain (előbb ez, éles átállás nélkül):** Zero Trust → Networks → Tunnels → a tunnel → Published
   application routes → **Add**: pl. `period-teszt.tinyaiapp.com` → HTTP → `company-web:80`. A `tinyaiapp.com` zóna már
   a Cloudflare-nél van, így a CNAME automatikusan létrejön, törölnivaló rekord nincs. **Cloudflare Access alkalmazás**
   is kell erre a hosztnévre (csak a tulajdonos léphet be), hogy a keresők ne lássák. Itt nézzük át az oldalt.
5. **`period.hu` DNS a Cloudflare-hez** (A lépés a `period-hu-dns.md`-ben): zóna hozzáadása, a rekordok pontos átmásolása
   (levelezés: MX, SPF, DKIM stb., "DNS only"), névszerverváltás a silicium.eu panelén. Az oldal és a levelezés közben
   változatlan marad (a Wix-es A/CNAME rekordok átmenetileg megmaradnak).
6. **Éles átállás** (C lépés a `period-hu-dns.md`-ben), csak az SEO-előfeltételek teljesülése után: a Cloudflare-ben a
   `period.hu` és a `www.period.hu` rekord cseréje a tunnelre, útvonalak: `period.hu` → `company-web:80`, a `www` pedig
   Redirect Rule-lal (301) a gyökérre. A levelezési rekordokhoz **nem nyúlunk**.
7. **Ellenőrzés kívülről:** `https://period.hu` belépés nélkül betölt, a próba-aldomain és a `https://dash.tinyaiapp.com`
   pedig továbbra is az Access belépést kéri. Levél küldése és fogadása is próbaképp.
   (A `tinyaiapp.com` gyökér GoDaddy Airo mintaoldalának kikapcsolása külön teendő, attól függ, mi lesz a gyökérrel.)
8. **Cache (nem kötelező):** Cloudflare Cache Rule a statikus fájlokra, pl. `*.css|*.js|képek`, Edge TTL 1 nap.

### Frissítés
Kézzel, ugyanúgy, mint a dashboardnál: `cd ~/website && git pull && docker compose up -d --build`.
A tulajdonos most **nem kér** automatikus deployt (Coolify-t sem, időzített `git pull`-t sem).

### Visszaállás, ha baj van
`cd ~/website && docker compose down` (volume törlés nélkül). Ezután töröld a tunnel új útvonalait
(a próba-aldomainét, és ha már megtörtént az éles átállás, a `period.hu`-ét és a `www.period.hu`-ét).
A dashboardot ez nem érinti. Az éles átállás és a névszerverváltás visszaállása a
`Kazemester/perioddesign` repó `deploy/period-hu-dns.md` fájljának 6. szakaszában van.

## 5. Nyitott kérdések (a céges oldal session-je töltse ki)
- [x] Milyen technológiában készül az oldal (statikus / Node / WordPress)? Hol a repója?
  → **Statikus** (Vite + React build, `nginx:1.27-alpine`). Repó: `Kazemester/perioddesign`,
  ág: `claude/period-hu-react-migration-pipkq3`. Telepítési leírás: `deploy/README.md` abban a repóban.
- [ ] Van-e kapcsolati űrlap, és hova menjenek a levelek?
  → Az oldalon van űrlap, de **még nem küld semmit** (nincs háttérszolgáltatás, nincs valós e-mail cím). Nyitott.
- [ ] `www` → gyökér átirányítás, vagy fordítva (a `period.hu`-n)?
  → Nyitott. Javaslat: Redirect Rule, `www` → gyökér (301).
- [ ] Kell-e analitika (pl. Cloudflare Web Analytics: süti nélküli, ingyenes)?
  → Nyitott. A mostani telepítésben nincs analitika.
- [x] Melyik domainre kerül az éles céges oldal?
  → **`period.hu`** (nem a `tinyaiapp.com`). A DNS most a Wixnél van, a levelezés a Sigmanetnél, a regisztrátor a
  silicium.eu. Terv, rekordlista és visszaállás: `Kazemester/perioddesign` → `deploy/period-hu-dns.md`. Még nincs végrehajtva.
- [x] Külön tunnel legyen a céges oldalnak, vagy maradjon a közös a dashboarddal?
  → **Külön tunnel** (döntés: 2026-12-14, lásd 4. szakasz, Elv).
- [ ] Mi legyen a `tinyaiapp.com` gyökerével és a `www`-val? Jelenleg GoDaddy Airo mintaoldal; kikapcsolás, átirányítás
  a `dash.`-ra, vagy marad?
- [ ] A `period.hu` éles átállása előtt az SEO-előfeltételek (canonical, `sitemap.xml`, `robots.txt`, 301 a régi Wix
  címekről, oldalankénti cím és leírás, 404-es oldal, képoptimalizálás) teljesülnek-e. Lista: `period-hu-dns.md` 5. szakasz.

## 6. Napló
Formátum: `ÉÉÉÉ-HH-NN — ki (session) — mit`

- 2026-12-14 — dashboard session — Megírtam ezt a jegyzetet. A céges oldal még nincs fent; a tinyaiapp.com a GoDaddy mintaoldalát mutatja.
- 2026-12-14 — céges weboldal session (perioddesign) — Típus: **statikus** (Vite + React build → nginx). Elkészült a telepítőcsomag a `Kazemester/perioddesign` repóban (ág: `claude/period-hu-react-migration-pipkq3`, commit `95331e5`): `Dockerfile`, `docker-compose.yml` (alias `company-web`, hálózat `dashboard_default`), `deploy/nginx.conf`, `deploy/README.md`. Helyben tesztelve (x86_64, a `dashboard_default` hálózatot szimulálva): a 3. lépés ellenőrzése `200 OK`, SPA-útvonalak, cache és fejlécek rendben. **A VM-en, a Cloudflare-en és a GoDaddy-n nem módosítottam semmit**, a dashboardot sem. Még nincs `~/website`, nincs tunnel-útvonal, a DNS rekordok érintetlenek, a tinyaiapp.com továbbra is a mintaoldalt mutatja. ARM64-en még nem próbáltam. Hátralévő lépések a VM-en, Cloudflare-en és GoDaddy-n: `deploy/README.md`. Az 5. szakaszban frissítettem a nyitott kérdéseket.
- 2026-12-14 — céges weboldal session (perioddesign) — **Javítottam ezt a jegyzetet**, mert a céges oldal éles címe nem a `tinyaiapp.com`, hanem a **`period.hu`** (DNS a Wixnél, levelezés a Sigmanetnél, regisztrátor a silicium.eu, nincs DNSSEC). Módosult: a 3. szakasz (a `tinyaiapp.com` gyökérre már nem a céges oldal jön; `period.hu` bekezdés), a 4. szakasz Elv (a közös tunnel hátránya, a külön tunnel mint javaslat, Access a próba-aldomainre), a Lépések 4–7. pontja (próba-aldomain → `period.hu` DNS a Cloudflare-hez → éles átállás → ellenőrzés), a Visszaállás és az 5. szakasz. A részletes terv a `Kazemester/perioddesign` repó `deploy/period-hu-dns.md` fájljában van (commit `933e15e`). **A VM-en, a Cloudflare-en, a Wixen, a silicium.eu-n és a GoDaddy-n nem módosítottam semmit.**
- 2026-12-14 — céges weboldal session (perioddesign) — **Terv módosult, a VM-en nem változott semmi.** A tulajdonos döntött: a céges oldal önálló stack **saját tunnellel**, közös hálózat nélkül a dashboarddal (a tinyaiapp leállhat vagy költözhet). Az oldal típusa a statikus helyett **Node app** lesz (Next.js SSR, saját PostgreSQL az analitikához és az adminhoz), a statikus csomag csak átmeneti. Várható erőforrás: a `web` ~100–300 MB (lásd a típustáblát), plusz egy saját PostgreSQL-konténer. Frissítettem a 4. szakasz Elv részét és az 5. szakasz külön tunnel kérdését. Részletes terv: `Kazemester/perioddesign` → `docs/TERVEZET.md` (commit `3486030` a perioddesign `claude/period-hu-react-migration-pipkq3` ágán).
- 2026-12-14 — céges weboldal session (perioddesign) — **Terv módosult, a VM-en nem változott semmi.** A tulajdonos döntött: a Potree-pontfelhők **saját fájlként a VM-en** lesznek (nem külső tárhelyről), saját nézegetővel. Ez tárhelyet igényel (a pontfelhők nagyok lehetnek): külön volume-on, a mentésbe és a költöztetésbe bevonva. A pontfelhők feltöltése előtt ellenőrizni kell a VM lemezének szabad helyét. Az `/admin` Cloudflare Access mögé kerül (új Access alkalmazás a `period.hu` `/admin` útvonalára, ezt majd a tulajdonos állítja be a Cloudflare-ben). Részletek: `Kazemester/perioddesign` → `docs/TERVEZET.md` (commit `44b6be7`).
- 2026-12-14 — céges weboldal session (perioddesign) — **Elkészült az új Next.js alkalmazás és az új Docker-csomag, a VM-en nem változott semmi.** A `Kazemester/perioddesign` repóban (`claude/period-hu-react-migration-pipkq3` ág, commit `50669db`): `web/Dockerfile`, `web/docker-compose.yml`, `web/.env.example`, `web/README.md`. Saját compose projekt (`period`), saját hálózat, nincs nyitott port, a `cloudflared` a `tunnel` profil mögött van (a saját tunnel tokenje a VM-en lévő `web/.env`-ben lesz, nem a repóban). A `web` szolgáltatás `mem_limit: 768m`, a képoptimalizáló gyorsítótára külön volume (`period_image-cache`). Indítás a repó gyökeréből: `docker compose -f web/docker-compose.yml up -d --build`. Helyben (x86_64) tesztelve: build ~90 mp, futás ~60 MB RAM, oldalak 200, régi címek átirányítva, ismeretlen cím 404. **ARM64-en még nem próbáltam.** Az `ALLOW_INDEXING=false` alapértelmezés miatt a `robots.txt` mindent tilt az éles átállásig. A korábbi statikus csomag (`company-web`) átmeneti maradt, a `web/` váltja. Még nincs adatbázis és analitika (2. fázis).
- 2026-12-15 — céges weboldal session (perioddesign) — **Terv és csomag módosult, a VM-en nem változott semmi.** A `Kazemester/perioddesign` repó `web/docker-compose.yml` fájlja új bind mountot vár: a **pontfelhők mappáját** a VM-en (`POINTCLOUD_DIR`, alapértelmezés `/srv/period/pointclouds`, a konténerben csak olvasható), ide kerülnek a Potree 2.0 fájlok (PotreeConverter 2.x kimenete, a Culinaris kb. 300 MB). **A VM-en létre kell hozni a mappát, és előtte ellenőrizni a lemez szabad helyét.** Átmenetileg a `PC_UPSTREAM` változóval a Culinaris a mostani R2 tárhelyről is kiszolgálható. A `web` szolgáltatás a `/pointclouds/...` útvonalon szolgálja ki a fájlokat (Range-támogatással). Helyben tesztelve, a VM-en még nem. Részletek: `web/README.md` (Pontfelhők szakasz).
- 2026-12-15 — céges weboldal session (perioddesign) — **Terv és csomag módosult, a VM-en nem változott semmi.** A `Kazemester/perioddesign` repó `web/docker-compose.yml` fájlja most már egy **saját PostgreSQL konténert** (`db`, `postgres:16-alpine`, `mem_limit: 512m`, named volume `period_db-data`) is indít az analitikához. Az adatbázis jelszavát, az `ANALYTICS_SECRET` titkot és az `/admin` védelméhez a Cloudflare Access `CF_ACCESS_TEAM` és `CF_ACCESS_AUD` értékét a VM-en lévő `web/.env`-be kell írni (minta: `web/.env.example`, a repóban nincs titok). Az `/admin` addig 404-et ad, amíg ezek nincsenek beállítva. **A `period_db-data` volume az analitika adatbázisa: tilos `docker compose down -v`, `docker volume prune`.** Mentés: `docker compose -f web/docker-compose.yml exec db pg_dump -U period period > period-$(date +%F).sql`. Helyben (x86_64) tesztelve, a VM-en még nem.
- 2026-12-15 — céges weboldal session (perioddesign) — **Csomag javítva, a VM-en nem változott semmi.** A `Kazemester/perioddesign` repó `web/docker-compose.yml` fájljában YAML-hiba volt (a `volumes` kulcs a `depends_on` sorának végére csúszott), a VM-en nem indult volna; javítva (`docker compose config` hibátlan), commit `a212540`. Az image helyben (x86_64) felépült és fut, az analitika a konténerből Postgresbe ír. ARM64-en és a valódi VM-en nem próbáltam. Új leírás az első próbához: `docs/VM-PROBA.md` a perioddesign repóban (próba-cím a `tinyaiapp.com` zónán, pl. `period-proba.tinyaiapp.com`, külön `period` tunnellel és Accessszel; a `period.hu` DNS-e nem változik). Új memóriaigény a `period` stackre: web 768 MB + db 512 MB limit.
