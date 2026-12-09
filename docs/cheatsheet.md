# Docker cheatsheet

## Modul 0: Docker-basics

### Begreber

| Begreb | Forklaring |
|---|---|
| **Image** | Read-only opskrift: base-system, afhængigheder, kode og startkommando. Ændres aldrig, men bygges på ny. Svarer til en `class`. |
| **Container** | En kørende instans af et image. Svarer til `new Class()`. Der kan være mange containere fra samme image. |
| **Skrivbart lag** | Et tyndt lag oven på imaget, som containeren skriver i. Det forsvinder, når containeren slettes. |
| **Volume** | Lagerplads, som Docker styrer uden for containeren, og som monteres ind i en mappe. Den overlever `docker rm` ("USB-nøglen"). |
| **Mount-sti** | Mappen inde i containeren, hvor volumet dukker op (`-v navn:/sti`). Kun filer i den mappe havner i volumet. |
| **Layer** | Hver instruktion i Dockerfilen giver et lag. Et image er en stak af lag. Docker gemmer hvert lag én gang og deler det mellem images. |
| **Build cache** | Uændrede lag genbruges (`CACHED`). Hvis et lag ændrer sig, bygges **det og alt ovenover** igen. |
| **Build context** | De filer, Docker må se under en build. Det er `.` i `docker build -t navn .`. |
| **Registry** | En server med images, fx Docker Hub (standard) eller GHCR. |
| **Pull** | At hente et image fra et registry. Sker automatisk, hvis imaget ikke findes lokalt. |
| **Tag** | Versionsetiketten i `navn:tag`, fx `alpine:3.21`. Uden tag bruges `:latest`. Svarer til `react@18`. |
| **Digest** | Et unikt fingeraftryk af et image (`alpine:3.21@sha256:...`). Kan ikke flyttes, i modsætning til et tag. |

### Tommelfingerregler
- **Rækkefølge i Dockerfilen:** Det, der sjældent ændrer sig, skal stå øverst, og det, der ofte ændrer sig, nederst. Så rammer I cachen.
- **Vælg det mindste base-image, der dækker behovet**, fx `alpine` (~13MB) frem for `ubuntu` (~177MB i vores test). Det er hurtigere og giver færre sikkerhedshuller. Alpine kan dog give problemer med nogle native Node-pakker. Mellemvejen er `-slim`.
- **Lås versionen fast**, fx `alpine:3.21` og ikke `alpine`. `latest` er bare det, I sidst har pullet, og det kan være forskelligt fra maskine til maskine.
- **Navngiv images som images**, fx `besked` og ikke `besked-container`.
- **Kommandoen fejler, men burde virke?** Skriv den igen i hånden. Lange bindestreger (`–`) og usynlige tegn fra kopieret tekst snyder.

### Dockerfile

```dockerfile
FROM <image>:<tag>          # base-image, hvis lag bliver en del af jeres image
COPY <fra-host> <til-image> # kopierer filer fra build context ind i imaget
CMD ["program", "arg"]      # startkommando (exec form, anbefales)
```

- **Exec form** `CMD ["cat", "fil"]` kører programmet direkte, så stop-signaler når frem.
- **Shell form** `CMD cat fil` kører via `/bin/sh -c`, og så når signaler ikke altid frem til jeres proces.

### Kommandoer

**Containere**

| Kommando | Hvad den gør |
|---|---|
| `docker run <image> [kommando]` | Opret og start en ny container (puller imaget, hvis det mangler) |
| `docker run -it <image> sh` | Interaktiv shell i containeren (`-i` = input, `-t` = terminal). `exit` for at komme ud |
| `docker run --rm ...` | Slet containeren automatisk, når den stopper |
| `docker run --name <navn> ...` | Giv **containeren** et navn. Tilslutter **ikke** et volume! |
| `docker run -v <volume>:<sti> ...` | Montér et named volume i mappen `<sti>` i containeren |
| `docker ps` | Vis kørende containere |
| `docker ps -a` | Vis **alle** containere, også stoppede |
| `docker rm <navn/id>` | Slet en container og dens skrivbare lag |

**Images**

| Kommando | Hvad den gør |
|---|---|
| `docker build -t <navn>[:tag] .` | Byg et image fra Dockerfilen med `.` som build context |
| `docker images` | Vis lokale images (kolonnen `IMAGE` = `navn:tag`) |
| `docker history <image>` | Vis imagets lag, og hvad de fylder |
| `docker pull <image>:<tag>` | Hent et image fra et registry uden at køre det |
| `docker rmi <image>` | Slet et image |

Et image-ID kan bruges i stedet for et navn. De første tegn er nok, fx `docker history 28b9`.

**Volumes**

| Kommando | Hvad den gør |
|---|---|
| `docker volume ls` | Vis volumes |
| `docker volume inspect <navn>` | Vis detaljer, fx hvor dataene ligger |
| `docker volume rm <navn>` | Slet et volume (kun hvis ingen container bruger det, heller ikke stoppede) |

### Hvad overlever hvad?

| Handling | Skrivbart lag | Image | Volume |
|---|---|---|---|
| Container stopper (`exit`) | Bliver | Bliver | Bliver |
| `docker rm <container>` | **Væk** | Bliver | Bliver |
| `docker rmi <image>` | – | **Væk** | Bliver |
| `docker volume rm <navn>` | – | – | **Væk** |

---

## Modul 1: Repo-struktur uden workspaces

### Struktur
```
docker/
├── clients/website/   ← Next.js: egen package.json, yarn.lock, node_modules, .gitignore
├── services/api/      ← Hono:    egen package.json, yarn.lock, node_modules, .gitignore, .env(.example)
└── (roden: kun fælles ting, fx .gitignore til .DS_Store og .idea/, ingen package.json)
```
Hver service er selvstændig, så **build context = service-mappen** (`docker build clients/website`). Workspaces og delt kode kommer først i modul 11.

### Begreber

| Begreb | Forklaring |
|---|---|
| **Monorepo** | Flere projekter i ét repo. Fordele: delt kode, atomiske ændringer på tværs af projekter (én commit/PR) og ét sted til CI. Ulemper: størrelse, overblik, og at CI og Docker let kommer til at bygge mere end nødvendigt. |
| **Workspaces** | Pakkemanageren samler projekter med én lockfil og én `node_modules` i roden (hoisting) og lægger symlinks til egne packages. Bruges ikke før modul 11. |
| **Runtime-adapter (Hono)** | Hono kører på mange runtimes. `@hono/node-server` kobler appen til Node's HTTP-server. Runtime bestemmer base-image (`node` vs. `bun`). |
| **Konfiguration via env** | Koden læser `process.env.X ?? standard`. Samme kode/image i alle miljøer, og kun konfigurationen ændres udefra. |
| **`.env` / `.env.example`** | `.env` = lokale værdier, aldrig i git eller images. `.env.example` = skabelon uden hemmeligheder, committes. |
| **Port** | Kun én proces kan lytte på en given port på en maskine (`EADDRINUSE`). Containere har hver deres netværk og porte. Konflikten opstår kun ved port mapping på værtsmaskinen. |
| **Port mapping** | `-p <port-på-maskinen>:<port-i-containeren>`, fx `-p 3001:3000`. (Bruges i modul 2.) |
| **Corepack / `packageManager`** | Feltet `"packageManager": "yarn@1.22.22"` i `package.json` fortæller Node's indbyggede Corepack, hvilken yarn-version der skal bruges. Relevant i Docker. |
| **`engines`** | `"engines": { "node": "..." }` beskriver, hvilken Node-version projektet kræver. yarn 1 **afviser** `yarn install`, hvis versionen ikke matcher. |

### Kommandoer og flag

| Kommando | Hvad den gør |
|---|---|
| `PORT=4000 yarn dev` | Sæt en env-variabel kun for denne kommando. Den vinder over `.env` |
| `tsx watch --env-file-if-exists=.env src/index.ts` | Indlæs `.env`, hvis den findes (Node 22-flag, virker også med tsx) |
| `git status --short --ignored` | Vis også ignorerede filer (`!!`). `??` = ny fil, der ikke er ignoreret |
| `git rm -r --cached <sti>` | Fjern filer fra git, men behold dem på disken. Nødvendigt, når noget allerede er committet og bagefter tilføjes til `.gitignore` |
| `find . -name node_modules -type d -prune` | Find alle `node_modules`-mapper |

### Tommelfingerregler
- **`.gitignore` virker ikke bagud.** Allerede committede filer skal fjernes med `git rm --cached`, og de ligger stadig i historikken. Derfor må en rigtig `.env` aldrig committes, heller ikke én gang.
- **`.gitignore` ≠ `.dockerignore`.** Docker læser ikke `.gitignore`. Hemmeligheder skal også stå i `.dockerignore` (modul 2).
- **Pas på brede mønstre:** `.env*` ignorerer også `.env.example`. Brug præcise mønstre eller en undtagelse med `!.env.example`.
- **Scaffold-værktøjer** (`create-next-app`, `create-hono`) laver gerne ekstra filer: egen `.git`, forkert lockfil eller `pnpm-workspace.yaml`. Tjek altid, hvad de har lavet.
- **Hold versioner ens:** `@types/node` skal passe til den Node-version, I kører (`^22` til Node 22).
- **Fast version eller interval:** Lås den præcise version dér, hvor der bygges og køres (Docker-imaget i produktion). Hvor mennesker udvikler lokalt, er et interval (`22.x`) mere praktisk.
