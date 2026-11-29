# Etap 5 — Wdrożenia na środowiska (CD) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **Wersja:** 2026-11-22 — zastępuje plan z 2026-06-17 (historia w git). Pisany do zatwierdzonej rewizji specu.
> **Rewizja 2026-11-28 (review PR #54):** para digestów z buildu do produkcji (manifest staging zamiast Deployments API), sekrety tylko w krokach, smoke bez hasła w argv i bez Bash 4, Task 3 po ochronie `main` (#26), kontrprzykład bramki na commicie z finalnym workflow.
> **Rewizja 2026-11-27 (#40):** klucz cosign w środowisku `signing` i osobny job `sign`; sekrety do `deploy.yml` po nazwie; akcje przypięte do SHA; gałąź i PR na każde zadanie.

**Goal:** Pipeline CD, który podpisuje obrazy z `main`, promuje ten sam digest przez efemeryczne środowiska dev → staging → production (produkcja tylko po zielonym staging i zatwierdzeniu), z testem dymnym po każdym wdrożeniu i GitHub Release na końcu.

**Architecture:** Job `docker` buduje i wypycha obrazy, job `sign` (środowisko `signing`) podpisuje je po digeście. Joby `deploy-*` w `.github/workflows/ci.yml` wywołują reużywalny `.github/workflows/deploy.yml` (`workflow_call`, wejście `environment`). Deploy: rozwiązanie digestu z `:<sha7>` → `cosign verify` (klucz + keyless) → `docker compose -f docker-compose.deploy.yml up --wait` → `scripts/smoke-test.sh` → `down -v`. Backend dostaje `SEED_ON_START`.

**Tech Stack:** GitHub Actions (reusable workflows, Environments, artefakty i Actions API), Docker Compose, GHCR, cosign v3.1.4 (Sigstore), crane v0.22.1, bash + curl + jq, Zod 4, Vitest.

**Spec:** [`docs/superpowers/specs/2026-06-17-etap5-wdrozenia-design.md`](../specs/2026-06-17-etap5-wdrozenia-design.md) · ADR: [0012](../../adr/0012-promocja-obrazu-reuzywalny-deploy.md), [0013](../../adr/0013-podpisy-obrazow-cosign.md)

## Global Constraints

- **Gałąź i PR na każde zadanie.** Każdy task to osobna gałąź od aktualnego `main` (po merge'u poprzedniego) i osobny PR z `Closes #N`; bez worktree. Commity: Conventional Commits, po angielsku, stopka `Co-Authored-By` z instrukcji sesji. Każdy task kończy się: push → `gh pr create` (`Closes #N`, stopka 🤖 z instrukcji sesji) → zielone CI → merge **po zgodzie użytkownika**. Przed pushem sprawdź, że PR poprzedniego zadania jest zmergowany, a własny PR nadal otwarty (`gh pr view <N> --json state`), inaczej commity utkną na zamkniętym PR-ze. Tablica: start → „In progress”, PR → „In review”, merge → „Done”.

  | Issue | Task | Gałąź | PR |
  |---|---|---|---|
  | #40 | dokumenty (spec, ADR-y, plan) | `docs/etap5-spec` | `Closes #40` |
  | #41 | 1: `SEED_ON_START` | `feat/etap5-seed-on-start` | `Closes #41` |
  | #42 | 2: compose wdrożeniowy + test dymny | `feat/etap5-deploy-compose` | `Closes #42` |
  | #43 | 3: ustawienia GitHuba | — | bez PR-a: zamknięcie komentarzem z dowodami (nazwy środowisk, zmiennych i sekretów, bez wartości) |
  | #44 | 4: job `docker` (digest) + job `sign` | `ci/etap5-docker-sign` | `Closes #44` (z `cosign.pub`) |
  | #45 | 5: `deploy.yml` + `deploy-dev`, `deploy-staging` | `ci/etap5-deploy` | `Closes #45` |
  | #46 | 6: ścieżka wydania | `ci/etap5-release` | `Closes #46` |
  | #47 | 7: dokumentacja (README) | `docs/etap5-readme` | `Closes #47` |
  | #48 | 8: `v0.5.0`, kontrprzykłady, zamknięcie | `docs/etap5-close` | `Closes #48` |

- **Kolejność 1 → 8; każdy merge zostawia zielony `main`.** Zmiany są przyrostowe i schowane za warunkami (`if:` na `main`/tagach, `SEED_ON_START` domyślnie `false`).

  | Task | Wymaga wcześniej | Dlaczego |
  |---|---|---|
  | 1, 2 | — | kod i lokalny test nie potrzebują klucza podpisującego |
  | 3 | ochrona `main` (#26) | przed zapisaniem klucza sprawdzić wymaganie PR, zielonego CI i ograniczenie obejść; przed wydaniem ograniczyć tworzenie, zmianę i usuwanie tagów `v*` do uprawnionych wydawców |
  | 4 | 3 | `sign` potrzebuje środowiska `signing` z kluczem; zalecane wcześniej `concurrency` na poziomie workflow (#30), żeby dwa przebiegi `main` nie ścigały się o `latest` (podpisy są per digest, więc kolejność przebiegów ich nie dotyczy) |
  | 5 | 1, 2, 3, 4 | wdrożenie potrzebuje środowisk z sekretami, compose, testu dymnego i podpisów do weryfikacji |
  | 6 | 5 | joby tylko na tagach `v*`; bez sensu przed działającym staging |
  | 7, 8 | 6 | dokumentacja i pierwsze wydanie |

  **Pułapka:** merge Task 4 lub 5 przed Task 3 sprawi, że GitHub sam utworzy brakujące środowisko, ale bez ochrony i bez sekretów, i job padnie (spec, sekcja 4). Jeśli dwa zadania nie mogą wejść osobno, idą w jednym PR-ze z kilkoma `Closes`.
- Runtime Node 24 LTS ([ADR-0014](../../adr/0014-runtime-node-24.md)); plan go nie zmienia, polecenia `npm` i obrazy już go używają.
- Repo: `LukasBola/dev-ops-teamable-app`; obrazy: `ghcr.io/lukasbola/teamable-backend`, `ghcr.io/lukasbola/teamable-frontend` (właściciel **małymi literami**: `${GITHUB_REPOSITORY_OWNER,,}`).
- Etykieta obrazu = pierwsze 7 znaków `git rev-parse HEAD` (`git rev-parse HEAD | cut -c1-7`, nie `--short`, które potrafi wydłużyć). Deploy zawsze po digeście `obraz@sha256:…`; nigdy `latest`. **Digestów nigdy nie rozwiązuj z etykiety** (`:<sha7>` przesuwa każdy „Re-run” joba `docker`): dev/staging biorą je z `needs.docker.outputs`, wydanie z manifestu staging (`staging-<run_id>-<run_attempt>.json`).
- Środowiska: `dev` (port 8081), `staging` (8082), `production` (8083); `BETTER_AUTH_URL=http://localhost:<port>`; `COMPOSE_PROJECT_NAME=teamable_<env>`.
- Tożsamość keyless: `https://github.com/LukasBola/dev-ops-teamable-app/.github/workflows/ci.yml@refs/heads/main`, wystawca `https://token.actions.githubusercontent.com`. Klucz publiczny: `cosign.pub` w korzeniu repo. Klucz prywatny i hasło: sekrety środowiska `signing` (policy `main`), nigdy sekrety repo.
- Sekrety nigdy w argumentach procesu ani w logach: hasła przez stdin/`env://`, `openssl … | gh secret set` (bez echa).
- Backend nie publikuje portu w `docker-compose.deploy.yml`.
- Komunikaty, komentarze, opisy testów — po polsku.
- **Akcje tylko przypięte do pełnego SHA z komentarzem wersji** (jak w `ci.yml` po #12; Dependabot je podbija). Akcje, które już są w `ci.yml` (`actions/checkout`, `docker/login-action` itd.), bierz z tym samym SHA co w `ci.yml`. Nowe (SHA sprawdzone 2026-11-27 przez `gh api repos/<repo>/commits/<tag>`): `sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3` z `cosign-release: v3.1.4`; `imjasonh/setup-crane@feee3b6bb0d4c68370f256a4502498c9227e5c6b # v0.7` z `version: v0.22.1` (sam loguje `crane` do ghcr.io tokenem `GITHUB_TOKEN`). v4.1.4 cosign-installer (2026-11-24, cosign v3.1.5) jest jeszcze w 7-dniowej karencji Dependabota — podbije ją PR Dependabota.
- cosign v3 (potwierdzone w `doc/cosign_sign.md`, `doc/cosign_verify.md` z taga v3.1.4 i w README cosign-installer): `cosign sign --yes [--key env://COSIGN_PRIVATE_KEY] <obraz@digest>`, hasło klucza z `COSIGN_PASSWORD`; `cosign verify --key cosign.pub` oraz `--certificate-identity` + `--certificate-oidc-issuer`. Dwa podpisy (kluczem i keyless) na jednym digeście to wzorzec z oficjalnego przykładu cosign-installer. v3 domyślnie zapisuje podpisy w nowym formacie bundle jako artefakty OCI 1.1 (referrers).
- **KRYTYCZNE — wyścig wdrożenia z budowaniem obrazu:** joby `deploy-*` muszą być w **tym samym** `ci.yml` co job `docker` i zależeć od niego przez `needs` (bezpośrednio albo łańcuchem). Osobny workflow (`cd.yml`) na ten sam `push` startuje równolegle z CI i robi `pull` obrazu, którego jeszcze nie ma; `workflow_run` usuwa wyścig, ale zostało odrzucone w [ADR-0012](../../adr/0012-promocja-obrazu-reuzywalny-deploy.md). Nie przenoś jobów wdrożeniowych do osobnego pliku i nie zastępuj `needs` warunkami `if:`. Ścieżka tagu `v*` nie potrzebuje joba `docker`: obraz zbudował wcześniej przebieg `main`, a `check-staging` bierze parę digestów z manifestu staging tego commita.
- Decyzja planu (spec 11 zostawia nazwy wykonawcy): re-tag `vX.Y.Z` robi osobny job `tag-release` po `check-staging`, a job `docker` na tagach jest pomijany. Dzięki temu tag na commicie niepromowalnym nie zostawia etykiety wersji w GHCR.
- Po każdym tasku zmieniającym kod: `graphify update .` (robi to też pre-commit).

## Review Focus

- **`BETTER_AUTH_URL` z ukośnikiem na końcu** (`http://localhost:8081/`): smoke musi obciąć `/` przed użyciem jako `Origin`, inaczej fałszywe 403 w kroku 4/5 → test w Task 2.
- **Hasło demo ze znakami `"`, `$`, `\`, spacją**: JSON logowania z `jq` czytającego wartości ze środowiska (`env.PASSWORD`), nie z `--arg` (argv) i nie sklejany w bashu → test w Task 2.
- **`:<sha7>` przesunięta po staging** (Re-run joba `docker` na `main`): wydanie bierze parę z manifestu staging albo się zatrzymuje → kontrprzykład w Task 8.
- **`DEMO_USER_EMAIL` z wielkimi literami** (`Demo@Example.com`): profil ma e-mail znormalizowany, smoke porównuje małymi literami → test w Task 2.
- **Warianty `SEED_ON_START`** (`'TRUE'`, `'1'`, `''`, brak) i produkcja bez `DEMO_*` przy `false` → testy w Task 1.
- **Tag wysłany razem z commitem** (`git push --follow-tags`): `check-staging` czerwony z czytelnym komunikatem, nie zatwierdzanie w ciemno → weryfikacja w Task 8.
- **Gałąź spoza `main` próbuje dostać klucz cosign** (zmieniony `if:` joba `sign`): środowisko `signing` odrzuca job, sekret nie trafia do runnera → kontrprzykład w Task 8.

---

## File Structure

| Plik | Odpowiedzialność |
|---|---|
| `backend/src/env.ts` | Schemat Zod: `SEED_ON_START` + wymóg `DEMO_*` przy `true` |
| `backend/src/index.ts` | Start: `connectDb()` → (seed) → `listen()` |
| `backend/src/__tests__/env.spec.ts` | Testy walidacji env |
| `docker-compose.deploy.yml` | Stack wdrożeniowy z obrazów po digeście |
| `scripts/smoke-test.sh` | Test dymny (5 kroków) |
| `cosign.pub` | Klucz publiczny do weryfikacji podpisu kluczem |
| `.github/workflows/ci.yml` | `docker` (digest), `sign` (podpisy, środowisko `signing`), `deploy-dev`, `deploy-staging`, `check-staging`, `tag-release`, `deploy-production`, `release` |
| `.github/workflows/deploy.yml` | Reużywalne wdrożenie jednego środowiska |
| `README.md`, `requirements.md`, `docs/adr/0012…`, `docs/adr/0013…` | Dokumentacja i dowody |

---

### Task 1: Backend — `SEED_ON_START`

**Files:**
- Modify: `backend/src/env.ts`
- Modify: `backend/src/index.ts`
- Test: `backend/src/__tests__/env.spec.ts`

**Interfaces:**
- Consumes: `seedDemoUser(): Promise<void>` z `backend/src/auth/demoUser.ts` (istnieje; czyta `DEMO_USER_*` z `process.env`).
- Produces: `Env.SEED_ON_START: boolean` (domyślnie `false`); zmienne env konsumowane przez obraz: `SEED_ON_START`, `DEMO_USER_EMAIL`, `DEMO_USER_PASSWORD`.

- [ ] **Step 1: Dopisz testy do `describe('parseEnv')` w `env.spec.ts`** (obiekt `valid` już jest w pliku)

```ts
it('SEED_ON_START domyślnie false; puste = false', () => {
  expect(parseEnv(valid).SEED_ON_START).toBe(false)
  expect(parseEnv({ ...valid, SEED_ON_START: '' }).SEED_ON_START).toBe(false)
})

it('SEED_ON_START rozumie true/TRUE/1 i false', () => {
  const demo = { DEMO_USER_EMAIL: 'demo@example.com', DEMO_USER_PASSWORD: 'haslo-demo-123' }
  expect(parseEnv({ ...valid, ...demo, SEED_ON_START: 'true' }).SEED_ON_START).toBe(true)
  expect(parseEnv({ ...valid, ...demo, SEED_ON_START: 'TRUE' }).SEED_ON_START).toBe(true)
  expect(parseEnv({ ...valid, ...demo, SEED_ON_START: '1' }).SEED_ON_START).toBe(true)
  expect(parseEnv({ ...valid, SEED_ON_START: 'false' }).SEED_ON_START).toBe(false)
})

it('rzuca dla nieprawidłowej wartości SEED_ON_START', () => {
  expect(() => parseEnv({ ...valid, SEED_ON_START: 'może' })).toThrow(/SEED_ON_START/)
})

it('SEED_ON_START=true bez danych demo rzuca i wymienia brakujące pole', () => {
  expect(() => parseEnv({ ...valid, SEED_ON_START: 'true' })).toThrow(/DEMO_USER_EMAIL/)
  expect(() =>
    parseEnv({ ...valid, SEED_ON_START: 'true', DEMO_USER_EMAIL: 'demo@example.com' }),
  ).toThrow(/DEMO_USER_PASSWORD/)
})

it('SEED_ON_START=false nie wymaga danych demo (produkcja)', () => {
  expect(() => parseEnv({ ...valid, SEED_ON_START: 'false' })).not.toThrow()
})
```

- [ ] **Step 2: Uruchom — oczekiwane FAIL**

Run: `cd backend && npx vitest run src/__tests__/env.spec.ts` (wymaga Dockera: globalSetup podnosi Mongo)
Expected: FAIL — `SEED_ON_START` to `undefined`, brak błędów walidacji.

- [ ] **Step 3: Rozszerz schemat w `backend/src/env.ts`**

Pole `SEED_ON_START: z.stringbool().default(false)` (Zod 4.6.7 w repo: `'TRUE'`, `'1'`, `'yes'` → `true`; `'może'` → błąd — sprawdzone). Na obiekcie `.superRefine`: gdy `SEED_ON_START` i brak `DEMO_USER_EMAIL` → issue `path: ['DEMO_USER_EMAIL']`, analogicznie `DEMO_USER_PASSWORD`; komunikat: `wymagane przy SEED_ON_START=true`. `parseEnv` bez zmian (składa ścieżkę i komunikat). `Env` nadal `z.infer<typeof schema>`.

- [ ] **Step 4: Uruchom — oczekiwane PASS**

Run: `cd backend && npx vitest run src/__tests__/env.spec.ts`
Expected: PASS (wszystkie testy pliku).

- [ ] **Step 5: Wywołaj seed w `backend/src/index.ts`**

W `main()`: `const { PORT: port, SEED_ON_START } = env()`; po `await connectDb()`, przed `createApp().listen(...)`: `if (SEED_ON_START) { await seedDemoUser(); console.log(\`Konto demo gotowe: ${process.env.DEMO_USER_EMAIL}\`) }`. Import z `./auth/demoUser.js`. Błąd seeda leci do istniejącego `main().catch` → `exit 1` (tak ma być: kontener padnie, `up --wait` się zaczerwieni).

- [ ] **Step 6: Pełne testy, typy, lint backendu**

Run: `cd backend && npm run type-check && npm run lint && npx prettier --check src && npm test`
Expected: wszystko zielone (w tym `layers.spec.ts` — `index.ts` może importować z `auth/`).

- [ ] **Step 7: Commit**

```bash
git add backend/src/env.ts backend/src/index.ts backend/src/__tests__/env.spec.ts
git commit -m "feat(backend): seed demo account on start when SEED_ON_START is set"
```

---

### Task 2: Compose wdrożeniowy i test dymny (lokalnie)

**Files:**
- Create: `docker-compose.deploy.yml`
- Create: `scripts/smoke-test.sh` (wykonywalny)

**Interfaces:**
- Consumes: obraz backendu z Task 1 (lokalnie budowany).
- Produces: compose czytający `BACKEND_IMAGE`, `FRONTEND_IMAGE`, `FRONTEND_PORT`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `SEED_ON_START`, `DEMO_USER_EMAIL`, `DEMO_USER_PASSWORD`; skrypt `scripts/smoke-test.sh <BASE_URL>` czytający `SMOKE_LOGIN` (`true` → krok 5), `DEMO_USER_EMAIL`, `DEMO_USER_PASSWORD`; kod wyjścia 0 = OK, ≠0 = błąd z komunikatem `Smoke FAIL: <krok>` na stderr.

- [ ] **Step 1: Napisz `docker-compose.deploy.yml`** wg specu, sekcja 3: `image: ${BACKEND_IMAGE:?ustaw BACKEND_IMAGE}` / `${FRONTEND_IMAGE:?…}`, `ports: ["${FRONTEND_PORT:?…}:80"]` tylko dla frontendu, healthchecki mongo i backend skopiowane z `docker-compose.yml` (mongosh ping; `wget -qO- http://localhost:3000/api/health`; 10s/5s/5), wolumeny `mongo-data` i `uploads:/app/data/uploads`, zmienne backendu jak w specu (`MONGODB_URI: mongodb://mongo:27017/teamable`, wymagane `:?`, opcjonalne `:-`).

- [ ] **Step 2: Napisz `scripts/smoke-test.sh`**

`#!/usr/bin/env bash`, `set -euo pipefail`. `BASE="${1:?Użycie: smoke-test.sh <BASE_URL>}"; BASE="${BASE%/}"`. Plik ciasteczek `mktemp` + `trap 'rm -f "$JAR"' EXIT`. Pomocnik `status() { curl -s -o /dev/null -w '%{http_code}' "$@"; }`; każdy krok kończy się `fail "<krok>"` (stderr + `exit 1`) przy złej odpowiedzi. Kroki 1–5 dokładnie jak w specu, sekcja 6:

1. `curl -fsS --retry 10 --retry-connrefused --retry-delay 2 "$BASE/api/health"` zawiera `"status":"ok"`.
2. `curl -fsS "$BASE/"` zawiera `<div id="app">`.
3. `status "$BASE/api/profile"` == `401`.
4. Logowanie nieistniejącym kontem `smoke-nobody@example.com` / `zle-haslo-123` z `-H "Origin: $BASE"` → `401` (403 = „BETTER_AUTH_URL nie zgadza się z adresem aplikacji”).
5. Gdy `SMOKE_LOGIN=true`: zaloguj konto demo z zapisem ciasteczek. `curl -fsS -b "$JAR" "$BASE/api/profile" | jq -e '.email == (env.DEMO_USER_EMAIL | ascii_downcase)'` musi zakończyć się sukcesem.

Ciało logowania (krok 4 i 5) zawsze tak — hasło nie trafia do argv:

```bash
EMAIL="$EMAIL" PASSWORD="$PASSWORD" jq -n '{email: env.EMAIL, password: env.PASSWORD}' \
  | curl … -H 'Content-Type: application/json' -H "Origin: $BASE" --data @- "$BASE/api/auth/sign-in/email"
```

Na końcu `echo "Smoke OK: $BASE"`. `chmod +x scripts/smoke-test.sh`.

- [ ] **Step 3: Lint skryptu**

Run: `brew install shellcheck && shellcheck scripts/smoke-test.sh`
Expected: brak ostrzeżeń.

- [ ] **Step 4: Podnieś stack lokalnie (obraz backendu z Task 1, frontend z GHCR)**

```bash
docker build -t teamable-backend:local backend
export BACKEND_IMAGE=teamable-backend:local
export FRONTEND_IMAGE=ghcr.io/lukasbola/teamable-frontend:latest   # lokalnie etykieta wystarczy; digest wstawia dopiero deploy.yml
export COMPOSE_PROJECT_NAME=teamable_local COMPOSE_FILE=docker-compose.deploy.yml FRONTEND_PORT=8081
export BETTER_AUTH_URL=http://localhost:8081/ SEED_ON_START=true
export DEMO_USER_EMAIL='Demo@Example.com' DEMO_USER_PASSWORD='Ha"s$lo \demo 123'
export BETTER_AUTH_SECRET=$(openssl rand -base64 32)
docker compose up -d --wait
```

Expected: `docker compose ps` — mongo i backend `healthy`, frontend `running`; `docker compose port backend 3000` nic nie zwraca (brak portu). Uwaga: `BETTER_AUTH_URL` celowo z `/` na końcu, e-mail z wielkimi literami, hasło ze znakami specjalnymi (Review Focus 1–3). Jeśli backend nie akceptuje URL-a z ukośnikiem, użyj `http://localhost:8081` w env backendu i `http://localhost:8081/` tylko jako argumentu skryptu.

- [ ] **Step 5: Ścieżka pozytywna**

Run: `SMOKE_LOGIN=true ./scripts/smoke-test.sh "$BETTER_AUTH_URL"`
Expected: `Smoke OK: http://localhost:8081`, kod 0.

- [ ] **Step 6: Kontrprzykład — zły `BETTER_AUTH_URL`**

Run: `BETTER_AUTH_URL=http://localhost:9999 docker compose up -d --wait backend && SMOKE_LOGIN=false ./scripts/smoke-test.sh http://localhost:8081`
Expected: kod ≠ 0, `Smoke FAIL` w kroku 4 (403). Potem przywróć `BETTER_AUTH_URL` i `docker compose up -d --wait backend`.

- [ ] **Step 7: Kontrprzykład — złe hasło demo w skrypcie**

Run: `DEMO_USER_PASSWORD=zle SMOKE_LOGIN=true ./scripts/smoke-test.sh http://localhost:8081`
Expected: kod ≠ 0, `Smoke FAIL` w kroku 5.

- [ ] **Step 8: Sprzątanie**

Run: `docker compose down -v`
Expected: kontenery i wolumeny `teamable_local_*` usunięte.

- [ ] **Step 9: Commit**

```bash
git add docker-compose.deploy.yml scripts/smoke-test.sh
git commit -m "feat(deploy): image-based compose stack and post-deploy smoke test"
```

---

### Task 3: Ustawienia GitHub — środowiska, sekrety, klucze cosign

> **Zmiany zewnętrzne (ustawienia repo, sekrety):** przed wykonaniem pokaż użytkownikowi listę poleceń i poczekaj na zgodę. Musi być skończony przed merge'em PR-a (spec, sekcja 4).

**Files:**
- Create: `cosign.pub`

**Interfaces:**
- Produces: Environments `dev`, `staging`, `production`, `signing` z policy i zmiennymi; sekrety środowisk `BETTER_AUTH_SECRET` (×3), `DEMO_USER_PASSWORD` (dev, staging), `COSIGN_PRIVATE_KEY` i `COSIGN_PASSWORD` (`signing`); **zero sekretów repo**; `cosign.pub` (lokalnie, commit w Task 4).

- [ ] **Step 1: Środowiska z regułami** (`R=LukasBola/dev-ops-teamable-app`)

```bash
for e in dev staging signing; do
  echo '{"can_admins_bypass":false,"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}' \
    | gh api -X PUT "repos/$R/environments/$e" --input -
  gh api -X POST "repos/$R/environments/$e/deployment-branch-policies" -f name=main -f type=branch
done
UID_=$(gh api user --jq .id)
echo "{\"can_admins_bypass\":false,\"reviewers\":[{\"type\":\"User\",\"id\":$UID_}],\"deployment_branch_policy\":{\"protected_branches\":false,\"custom_branch_policies\":true}}" \
  | gh api -X PUT "repos/$R/environments/production" --input -
gh api -X POST "repos/$R/environments/production/deployment-branch-policies" -f name='v*' -f type=tag
```

Przed wywołaniem sprawdź w dokumentacji REST „Create or update an environment”, że pole `can_admins_bypass` jest przyjmowane (w Context7 go nie znaleziono); bez niego admin może obejść reguły środowiska.

Expected: `gh api repos/$R/environments --jq '.environments[] | [.name, .can_admins_bypass] | @tsv'` → `dev`, `production`, `signing`, `staging`, każde z `false`.

- [ ] **Step 2: Zmienne** — `gh variable set <NAZWA> --env <env> --body <wartość>` dla tabeli ze specu, sekcja 4: `FRONTEND_PORT`, `BETTER_AUTH_URL`, `SEED_ON_START` (dev/staging `true`, production `false`), `DEMO_USER_EMAIL=demo@example.com` (dev, staging).

Expected: `gh variable list --env staging` pokazuje 4 zmienne, `--env production` 3.

- [ ] **Step 3: Sekrety środowisk** — bez echa wartości:

```bash
for e in dev staging production; do openssl rand -base64 32 | gh secret set BETTER_AUTH_SECRET --env "$e"; done
for e in dev staging; do openssl rand -base64 24 | gh secret set DEMO_USER_PASSWORD --env "$e"; done
```

Expected: `gh secret list --env dev` → 2 sekrety, `--env production` → 1.

- [ ] **Step 4: Para kluczy cosign** (w katalogu tymczasowym spoza repo)

```bash
brew install cosign && cosign version
cd "$(mktemp -d)" && export COSIGN_PASSWORD="$(openssl rand -base64 24)"
cosign generate-key-pair
gh secret set COSIGN_PRIVATE_KEY -R "$R" --env signing < cosign.key
printf %s "$COSIGN_PASSWORD" | gh secret set COSIGN_PASSWORD -R "$R" --env signing
cp cosign.pub <repo>/cosign.pub && rm -P cosign.key && unset COSIGN_PASSWORD
```

Expected: `gh secret list -R "$R" --env signing` → `COSIGN_PASSWORD`, `COSIGN_PRIVATE_KEY`; `gh secret list -R "$R"` (repo) → pusto; w drzewie roboczym tylko `cosign.pub` (zaczyna się od `-----BEGIN PUBLIC KEY-----`).

- [ ] **Step 5: Sprawdź lokalną wersję cosign**

Run: `cosign version`
Expected: `GitVersion: v3.x` (lokalna wersja zgodna z CI v3.1.4, żeby kontrprzykłady z Task 8 weryfikowały tym samym formatem).

- [ ] **Step 6: Zamknij #43 komentarzem z dowodami**

Wynik poleceń `Expected` z kroków 1–3 i 5 (nazwy środowisk, zmiennych i sekretów, **bez wartości**) jako komentarz w #43, potem `gh issue close 43`. `cosign.pub` zostaje nieśledzony do gałęzi Task 4.

---

### Task 4: Job `docker` (digest) + job `sign` (podpisy na `main`), pominięcie na tagach

**Files:**
- Modify: `.github/workflows/ci.yml` (job `docker`, nowy job `sign`)
- Create: `cosign.pub` (z Task 3)

**Interfaces:**
- Consumes: środowisko `signing` z sekretami `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD` (Task 3); zalecane: `concurrency` w `ci.yml` (#30).
- Produces: outputy joba `docker`: `backend-digest`, `frontend-digest`; na `main` obrazy `:<sha7>` w GHCR, każdy digest podpisany keyless i kluczem przez job `sign`; na tagach `v*` oba joby pominięte. Job `sign` jest punktem, od którego zależą `deploy-*` (Task 5).

- [ ] **Step 1: Zmień job `docker`**

- `if: ${{ !startsWith(github.ref, 'refs/tags/') }}`.
- `permissions` bez zmian (`contents: read`, `packages: write`) — **bez** `id-token: write` i bez sekretów.
- Kroki build-push dostają `id: build-backend` / `id: build-frontend`; job wystawia `outputs: { backend-digest: ${{ steps.build-backend.outputs.digest }}, frontend-digest: ${{ steps.build-frontend.outputs.digest }} }`.

- [ ] **Step 2: Dodaj job `sign`**

- `needs: docker`, `if: github.ref == 'refs/heads/main'`, `runs-on: ubuntu-latest`, `environment: signing`, `permissions: { contents: read, packages: write, id-token: write }`.
- Kroki: `docker/login-action` (SHA jak w `ci.yml`; ghcr.io, `github.actor`, `secrets.GITHUB_TOKEN` — zapis podpisów do rejestru) → `sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3` (`cosign-release: v3.1.4`) → krok podpisu z `env:` `COSIGN_PRIVATE_KEY: ${{ secrets.COSIGN_PRIVATE_KEY }}`, `COSIGN_PASSWORD: ${{ secrets.COSIGN_PASSWORD }}`, `BACKEND_DIGEST: ${{ needs.docker.outputs.backend-digest }}`, `FRONTEND_DIGEST: ${{ needs.docker.outputs.frontend-digest }}`:

```bash
owner="${GITHUB_REPOSITORY_OWNER,,}"
for ref in "ghcr.io/$owner/teamable-backend@$BACKEND_DIGEST" "ghcr.io/$owner/teamable-frontend@$FRONTEND_DIGEST"; do
  cosign sign --yes "$ref"                                  # keyless (OIDC)
  cosign sign --yes --key env://COSIGN_PRIVATE_KEY "$ref"   # kluczem
done
```

Bez checkoutu: job nie potrzebuje kodu, więc kod z gałęzi nie wykonuje się obok klucza.

- [ ] **Step 3: Walidacja składni**

Run: `brew install actionlint && actionlint .github/workflows/ci.yml`
Expected: brak błędów.

- [ ] **Step 4: Commit i PR**

```bash
git add .github/workflows/ci.yml cosign.pub
git commit -m "ci(sign): sign pushed images in a separate job with the signing environment key"
```

Expected na PR: `docker` buduje bez push, `sign` pominięty. Przed merge'em: `gh api repos/$R/environments/signing --jq .name` → `signing` (Task 3 zrobiony).

- [ ] **Step 5: Po merge'u — przebieg na `main` i ręczna weryfikacja podpisów**

Run: `gh run watch $(gh run list --branch main --limit 1 --json databaseId --jq '.[0].databaseId')`, potem lokalnie dla obu obrazów `:<sha7 merge commita>`: `cosign verify --key cosign.pub …` oraz `cosign verify --certificate-identity "https://github.com/LukasBola/dev-ops-teamable-app/.github/workflows/ci.yml@refs/heads/main" --certificate-oidc-issuer https://token.actions.githubusercontent.com …`.
Expected: `docker` → `sign` zielone, obie weryfikacje przechodzą. Rozstrzygnięcia do ADR-0013 (niewiadome) z datą: czy GHCR przyjął podpisy v3 jako referrers (jeśli nie: `--registry-referrers-mode legacy`) i czy tożsamość keyless z joba ze środowiskiem jest `ci.yml@refs/heads/main`.

---

### Task 5: Reużywalny `deploy.yml` + `deploy-dev` i `deploy-staging`

**Files:**
- Create: `.github/workflows/deploy.yml`
- Modify: `.github/workflows/ci.yml` (nowe joby)

**Interfaces:**
- Consumes: `docker-compose.deploy.yml`, `scripts/smoke-test.sh` (Task 2), `cosign.pub` i podpisane obrazy (Task 4), zmienne i sekrety środowisk (Task 3).
- Produces: `deploy.yml` (`workflow_call`) z wymaganymi wejściami `environment`, `backend_digest`, `frontend_digest` i `on.workflow_call.secrets: { BETTER_AUTH_SECRET: { required: true }, DEMO_USER_PASSWORD: { required: false } }`. Job wybiera środowisko; caller przekazuje sekrety **po nazwie, nie `inherit`** (`BETTER_AUTH_SECRET` i — tylko dev/staging — `DEMO_USER_PASSWORD`; bez tego sekret środowiska jest pusty — spec, sekcja 4), a job jawnie sprawdza, że `BETTER_AUTH_SECRET` nie jest pusty. Wywołanie: `permissions: { contents: read, packages: read }`. Po udanym smoke staging publikuje manifest zawierający pełny SHA i dokładne referencje obu zweryfikowanych obrazów; nazwa artefaktu obejmuje `run_id` i `run_attempt`. Dev i production nie publikują manifestu staging.

- [ ] **Step 1: Napisz `deploy.yml`** wg szkicu ze specu, sekcja 5: job `deploy` z `environment: ${{ inputs.environment }}`, `concurrency: { group: "deploy-${{ inputs.environment }}", cancel-in-progress: false }`, `env` joba tylko z `vars.*` (bez sekretów), `COMPOSE_PROJECT_NAME: teamable_${{ inputs.environment }}`, `COMPOSE_FILE: docker-compose.deploy.yml`. Kroki (akcje po SHA, Global Constraints): `actions/checkout` (`persist-credentials: false`) → `docker/login-action` (ghcr.io, `github.actor`, `secrets.GITHUB_TOKEN`) → `sigstore/cosign-installer@756fe2d284c7292c4e9b62c8a28f1e5629c59532 # v4.1.3` (`cosign-release: v3.1.4`) → krok „Zweryfikuj podpisy” z `env:` `BACKEND_DIGEST: ${{ inputs.backend_digest }}`, `FRONTEND_DIGEST: ${{ inputs.frontend_digest }}`:

```bash
owner="${GITHUB_REPOSITORY_OWNER,,}"
id="https://github.com/${GITHUB_REPOSITORY}/.github/workflows/ci.yml@refs/heads/main"
for svc in backend frontend; do
  var="${svc^^}_DIGEST"; digest="${!var}"
  [[ "$digest" =~ ^sha256:[0-9a-f]{64}$ ]] || { echo "::error::Nieprawidłowy digest $svc: '$digest'"; exit 1; }
  ref="ghcr.io/$owner/teamable-$svc@$digest"
  cosign verify --key cosign.pub "$ref" > /dev/null
  cosign verify --certificate-identity "$id" \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com "$ref" > /dev/null
  echo "${svc^^}_IMAGE=$ref" >> "$GITHUB_ENV"
  echo "- $svc: \`$ref\`" >> "$GITHUB_STEP_SUMMARY"
done
```

→ krok Compose z `env:` `BETTER_AUTH_SECRET: ${{ secrets.BETTER_AUTH_SECRET }}`, `DEMO_USER_PASSWORD: ${{ secrets.DEMO_USER_PASSWORD }}`: `[ -n "$BETTER_AUTH_SECRET" ] || { echo "::error::Pusty BETTER_AUTH_SECRET w środowisku ${{ inputs.environment }}"; exit 1; }`, potem `docker compose pull` i `docker compose up -d --wait` → `./scripts/smoke-test.sh "$BETTER_AUTH_URL"` z `SMOKE_LOGIN: ${{ vars.SEED_ON_START }}` i tylko `DEMO_USER_PASSWORD` w `env` → tylko `if: inputs.environment == 'staging'`: `jq -n --arg sha "$(git rev-parse HEAD)" --arg backend "$BACKEND_IMAGE" --arg frontend "$FRONTEND_IMAGE" '{sha: $sha, backend: $backend, frontend: $frontend}' > "staging-$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT.json"` i `actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2` (`name: staging-${{ github.run_id }}-${{ github.run_attempt }}`, ten plik) → `if: failure()` `docker compose logs` → `if: always()` `docker compose down -v`. Kroki `logs` i `down` też interpolują compose (`${BETTER_AUTH_SECRET:?}`), więc dostają te same sekrety w `env` kroku.

- [ ] **Step 2: Dodaj joby w `ci.yml`**: `deploy-dev` (`if: github.ref == 'refs/heads/main'`, `needs: [docker, sign]`) i `deploy-staging` (`if` jak wyżej, `needs: [docker, deploy-dev]` — `needs.<job>` widzi tylko bezpośrednie zależności) — oba wywołują `deploy.yml` z interfejsu powyżej, z `backend_digest`/`frontend_digest` z `needs.docker.outputs`.

- [ ] **Step 3: Walidacja składni**

Run: `actionlint .github/workflows/ci.yml .github/workflows/deploy.yml`
Expected: brak błędów.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/deploy.yml .github/workflows/ci.yml
git commit -m "ci(deploy): reusable deploy workflow with signature verification, dev and staging jobs"
```

Expected na PR: joby `deploy-*` pominięte. Przed merge'em: Task 3 i 4 zrobione (`gh api repos/$R/environments --jq '.total_count'` → 4).

- [ ] **Step 5: Po merge'u — pierwszy przebieg CD na `main`**

Run: `gh run watch $(gh run list --branch main --limit 1 --json databaseId --jq '.[0].databaseId')`
Expected: `docker` → `sign` → `deploy-dev` → `deploy-staging` zielone; w Summary każdego deployu digesty obu obrazów, te same w dev i staging; przebieg ma artefakt `staging-<run_id>-<run_attempt>` z pełnym SHA merge commita i tymi samymi referencjami (`gh run download <run_id> -n staging-<run_id>-1`). Link do przebiegu zapisz do Task 8.

---

### Task 6: Ścieżka wydania — `check-staging`, `tag-release`, `deploy-production`, `release`

**Files:**
- Modify: `.github/workflows/ci.yml`

**Interfaces:**
- Consumes: manifest `staging-<run_id>-<run_attempt>.json` z udanego przebiegu `main` (Task 5), `deploy.yml` (Task 5), podpisane obrazy (Task 4).
- Produces: na tagu `v*`: łańcuch `e2e` → `check-staging` → `tag-release` → `deploy-production` → `release`.

- [ ] **Step 1: Dodaj joby** (wszystkie z `if: startsWith(github.ref, 'refs/tags/v')`)

- `check-staging`: `needs: e2e`, `permissions: { actions: read, contents: read }`. Rozwiąż tag do pełnego SHA commita. Przez Actions API wybierz najnowszą udaną próbę `ci.yml` dla `event=push`, `branch=main`, tego repo i dokładnego SHA. Pobierz jej `staging-<run_id>-<run_attempt>.json`; sprawdź SHA, dokładne nazwy obu obrazów i format digestów. Brak udanej próby lub jej manifestu = błąd z komunikatem „Brak potwierdzenia staging dla <SHA>”. Wystaw oba digesty jako outputy joba.
- `tag-release`: `needs: check-staging`, `permissions: { contents: read, packages: write }`. Użyj przypiętej wyżej akcji `setup-crane` (`imjasonh/setup-crane@feee3b6bb0d4c68370f256a4502498c9227e5c6b # v0.7`, `version: v0.22.1`). Dla obu obrazów wykonaj `crane tag "$repo@$digest" "$GITHUB_REF_NAME"` i sprawdź, że `crane digest "$repo:$GITHUB_REF_NAME"` zwraca oczekiwany digest.
- `deploy-production`: `needs: [check-staging, tag-release]`; wywołaj `deploy.yml` z `environment: production` i oboma digestami z `needs.check-staging.outputs`. Po zatwierdzeniu sprawdź oba podpisy i uruchom te same referencje.
- `release`: `needs: deploy-production`, `permissions: { contents: write }`, `gh release create "$GITHUB_REF_NAME" --generate-notes --verify-tag` z `GH_TOKEN`, `GH_REPO: ${{ github.repository }}`.

- [ ] **Step 2: Walidacja składni**

Run: `actionlint .github/workflows/ci.yml`
Expected: brak błędów.

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "ci(release): staging gate, version re-tag, production deploy and GitHub Release on v* tags"
```

---

### Task 7: Dokumentacja (README)

Kod CD jest już na `main` od Task 5–6, a pierwszy przebieg sprawdził Task 5, Step 5. Ten task dokłada tylko opis.

**Files:**
- Modify: `README.md` (nowa sekcja „Wdrożenia (Etap 5)” po „Docker (Etap 4)”)

- [ ] **Step 1: Sekcja w README** (po polsku, zwięźle): schemat przebiegu na `main` (`docker` → `sign` → dev → staging) i na tagu; jak wydać wersję (`git tag vX.Y.Z` po zielonym staging; co robi czerwony `check-staging`); lista Environments (w tym `signing`)/zmiennych/sekretów i odesłanie do Task 3 tego planu po polecenia; ręczna weryfikacja podpisu obrazu (`cosign verify --key cosign.pub …` i keyless z tożsamością z Global Constraints); lokalne uruchomienie `docker-compose.deploy.yml` (polecenia z Task 2, Step 4).

- [ ] **Step 2: Commit i PR**

```bash
git add README.md
git commit -m "docs(readme): CD pipeline, releases and signature verification"
```

Expected: CI na PR zielone; joby `sign`, `deploy-*`, `check-staging`, `tag-release`, `release` pominięte.

---

### Task 8: Wydanie, kontrprzykłady i zamknięcie etapu

**Files:**
- Modify: `docs/adr/0012-promocja-obrazu-reuzywalny-deploy.md`, `docs/adr/0013-podpisy-obrazow-cosign.md`, `docs/adr/README.md`, `requirements.md`

- [ ] **Step 1: Kontrprzykład bramki staging.** Z aktualnego `main` zawierającego kompletny workflow utwórz lokalną gałąź testową i pusty commit. Uprawniony wydawca oznacza ten commit testowym tagiem `v0.0.0-gate` i wypycha wyłącznie tag. Nie zmieniaj rulesetu na potrzeby testu.

Expected: `e2e` przechodzi, `check-staging` uruchamia się i zgłasza brak potwierdzenia staging dla tego SHA. `tag-release`, produkcja i release pozostają pominięte. Drugi przypadek: po udanym staging dla pary A zmiana etykiety testowej na parę B nie zmienia digestów wybranych do wydania. Zapisz wyniki obu prób.

- [ ] **Step 2: Kontrprzykłady podpisów** (lokalnie, `cosign` z Task 3):

```bash
cosign verify --key cosign.pub ghcr.io/lukasbola/teamable-backend:17c2148   # obraz sprzed podpisów
cosign verify --certificate-identity "https://github.com/LukasBola/dev-ops-teamable-app/.github/workflows/ci.yml@refs/heads/inna" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com ghcr.io/lukasbola/teamable-backend:<sha7 z Task 5, Step 5>
```

Expected: oba kończą się błędem (brak podpisu; niezgodna tożsamość). Te same polecenia z poprawną tożsamością i obrazem z Task 5 — sukces.

- [ ] **Step 2a: Kontrprzykład klucza na gałęzi** (Review Focus 6) — gałąź `test/signing-policy` od `main`, w `ci.yml` joba `sign` `if:` zmieniony na `true`, push (bez PR-a).

Expected: job `sign` czerwony z odmową środowiska (`… is not allowed to deploy to signing due to environment protection rules`), krok podpisu się nie uruchamia. Zapisz link, potem `git push origin --delete test/signing-policy` i usuń gałąź lokalnie.

- [ ] **Step 3: Wydanie `v0.5.0`**

```bash
git switch main && git pull && git tag v0.5.0 && git push origin v0.5.0
```

Expected: `check-staging` zielony → `tag-release` (GHCR: `:v0.5.0` z tym samym digestem co `:<sha7>`) → prośba o zatwierdzenie `production` → po zatwierdzeniu `deploy-production` zielony (smoke kroki 1–4) → `release` tworzy GitHub Release z notatkami (`gh release view v0.5.0`).

- [ ] **Step 4: Zamknij ADR-y i wymagania**

ADR-0012 i ADR-0013: status **Zaakceptowany**, w „Dowodach” SHA commitów Task 1–7 i linki do przebiegów (main, `v0.5.0`, kontrprzykład bramki, kontrprzykład `signing`); niewiadome rozstrzygnięte z datą (status deploymentu odczytany przez `check-staging`; zapis podpisów v3 w GHCR — referrers czy tryb legacy). `docs/adr/README.md`: statusy. `requirements.md`: status dokumentu v0.7 („Etap 5 — wdrożony”), 2.4 bez zmian (plan już podlinkowany).

- [ ] **Step 5: Commit i PR dokumentacji**

```bash
git switch -c docs/etap5-close
git add docs/adr requirements.md
git commit -m "docs(adr): accept ADR-0012 and ADR-0013 with Etap 5 evidence"
git push -u origin docs/etap5-close && gh pr create --fill   # w opisie Closes #48
```

---

## Self-Review (wykonany przy pisaniu)

- **Pokrycie specu:** §2 → Task 1; §3 → Task 2; §4 → Task 3; §5 docker/podpisy → Task 4, deploy.yml/dev/staging → Task 5, tag/prod/release → Task 6; §6 → Task 2 (+ wywołanie w Task 5); §7 → Task 8; §8 kontrprzykłady → Task 2, 8; §9 → Task 7, 8; §10 → Task 1–8.
- **Odstępstwo od szkicu specu:** re-tag w osobnym jobie `tag-release` po `check-staging` (nie w `docker`) — opisane w Global Constraints; spec §11 zostawia nazwy i kolejność wykonawcy, kryterium „ten sam digest” zachowane.
- **Rewizja 2026-11-28 (review PR #54):** `deploy.yml` bez `setup-crane` (digesty przychodzą z wejść, nie z `crane digest`); `check-staging` czyta manifest z Actions API zamiast Deployments API; otwarte: wybór manifestu po „Re-run failed jobs” (ADR-0012, Niewiadome).
- **Rewizja 2026-11-27 (#40):** Task 3 bez commita (zamknięcie komentarzem), `cosign.pub` w PR-ze Task 4; podpisy w jobie `sign` zamiast `docker`; weryfikacja pierwszego przebiegu przeniesiona z Task 7 do Task 4 (podpisy) i Task 5 (wdrożenie), bo każdy task wchodzi na `main` osobno.
- **Spójność nazw:** `BACKEND_IMAGE`/`FRONTEND_IMAGE` (Task 2 ↔ 5), `SMOKE_LOGIN` (Task 2 ↔ 5), `SEED_ON_START` (Task 1 ↔ 2 ↔ 3 ↔ 5), `cosign.pub` (Task 3 ↔ 5 ↔ 8).
