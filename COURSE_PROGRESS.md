# Course progress

## Setup (tjekket 2026-12-09)
- OS: macOS 26.6.2 på Apple Silicon (arm64). Relevant i modul 7: multi-platform builds (arm64 vs amd64).
- Node: v22.23.4
- yarn: 1.22.22 (Classic). Afklar inden modul 1, om vi bliver på Classic eller skifter til Berry.
- Docker Engine: 29.7.2, Docker Compose: v5.4.0
- Docker-erfaring: ingen (hele teamet). Start helt fra bunden, og forklar begreber uden at forudsætte noget.

## Status
| Modul | Emne | Status |
|---|---|---|
| 0 | Docker-basics | Opgave A–D færdig og reviewet. Tegning lavet (`docs/diagrams/00-basics.excalidraw`, PNG-eksport mangler). Quiz bestået (4/4). Cheatsheet skrevet. **Færdig** (PNG-eksport af tegningen mangler) |
| 1 | Repo-struktur uden workspaces | **Færdig.** Quiz bestået (4/4), cheatsheet skrevet. Mangler: rettelser fra review, engines-beslutning, PNG-eksport og commit |
| 2 | Next.js i Docker (build context `clients/website`) | - |
| 3 | Compose-struktur | - |
| 4 | Hono REST API (lokale zod-schemas) | - |
| 5 | Traefik | - |
| 6 | Postgres | - |
| 7 | GitHub Action release | - |
| 8 | Seeding | - |
| 9 | Tests i release-action | - |
| 10 | Drizzle-overvejelse | - |
| 11 | Migrering til pnpm-monorepo (workspaces, `packages/`, delte schemas, RPC) | - |
| 12 | SPA-client (`clients/app`) | - |
| 13 | Delt Tailwind-package | - |

## Beslutninger
- **Planændring 2026-12-09 (CLAUDE.md opdateret):** Ingen yarn workspaces. Hver service har sin egen `package.json` og `yarn.lock`, og der er ingen `packages/` før modul 11, hvor der skiftes til et pnpm-monorepo. Den første opgave i modul 1 (med workspaces) er droppet. Snakken om workspaces, symlinks og hvad Docker skal have med (rodens `package.json`, `yarn.lock`, `packages/`) genbruges i modul 11.
- Cheatsheet: Claude skriver og vedligeholder `docs/cheatsheet.md`. CLAUDE.md punkt 9 er rettet tilsvarende.
- Tegninger: Claude laver `.excalidraw`-filen, og teamet åbner den i deres Excalidraw-plugin og eksporterer en PNG med "Embed scene" til `docs/diagrams/`. JetBrains-pluginnet kan ikke åbne filerne, så teamet bruger excalidraw.com (Cmd+O) i browseren indtil videre.

- Modul 1: Teamet bad Claude skrive port-opsætningen for api'et ("skriv det for os"). `PORT` fra env med standardværdien 3001, `.env` + `.env.example`, og `tsx watch --env-file-if-exists=.env`. Princip: samme image i alle miljøer, og konfigurationen kommer udefra. Gentag i modul 3 (`environment:` i Compose) og modul 6 (secrets).

- Modul 1 review: To uafhængige projekter med hver sin `yarn.lock` og ingen filer i roden. `engines: 22.x` i begge. `.env*`-fejlen i website rettet, `pnpm-workspace.yaml` slettet, `.idea` fjernet fra git. Rettelser: `@types/node` matcher ikke Node 22 (api ^26, website ^20), `dist/` mangler i api's `.gitignore`, `packageManager` og `private` mangler i api. Ikke committet endnu.

- Modul 1 quiz: (1) build context = hele repoet: rigtigt (api, `.env`). (2) `EADDRINUSE`: rigtigt. (3) Containere har egne porte: rigtigt, og port mapping er introduceret. (4) Fast version eller interval: valgte den præcise version og ændrede `engines` til `22.23.4` med det samme. Advaret om, at yarn 1 afviser `install` ved mismatch. Anbefaling: interval i `engines`, præcis version i `FROM`. Teamet skal beslutte.

## Emner vi har haft svært ved (gentages i senere moduler)
- **Volumes og mount-sti (modul 0):** Forvekslede `--name` (containernavn) med at tilslutte et volume, og forstod ikke `<volume>:<sti-i-container>`. Forklaret med en USB-nøgle-analogi. Svarede bagefter rigtigt på, at filer uden for mount-stien forsvinder. Gentag i modul 2 (bind mounts) og modul 6 (Postgres-volume).

- **Image-størrelse og base-image-lag (modul 0):** Svarede "ved ikke" til, hvorfor imaget fyldte 177MB. Efter hints forstod de, at `FROM` tager alle base-imagets lag med, og forudsagde korrekt ~13.6MB med alpine. Gentag i modul 2 (multi-stage) og modul 12 (sammenligning af image-størrelse).
- **Image-navne og tags:** Forvirret over `navn:tag` og den nye `IMAGE`-kolonne i `docker images`. Forklaret med npm-analogien `react@18`. En "No such image"-fejl skyldtes sandsynligvis et usynligt tegn eller en lang bindestreg.

## Noter
- Modul 1, indledende spørgsmål: Kendte fordelene ved monorepo (delt kode, delt tailwind). Kendte ikke workspaces/symlinks og fik et hint via Node-resolution i `node_modules`. Forudsagde selv, at `packages/shared` og `yarn.lock` mangler, hvis man kun kopierer `clients/website` ind i Docker. Brug det i modul 2.
- Modul 0 quiz: (1) hvad overlever `docker rm`: rigtigt. (2) Fejlfinding af volume-sti: rigtigt, så volume-emnet sidder nu. (3) Cache: forudsigelsen var rigtig, og "hvorfor" kom efter et opfølgende spørgsmål (laget under ændrer sig). (4) `latest` vs. fastlåst tag: rigtigt. De spurgte selv, hvornår `latest` giver mening. Lært: `latest` er kun det, man sidst har pullet, og pinning via digest. Gentag i modul 7 (tagging i CI).
- Modul 0 review: Dockerfile virker (`FROM ubuntu` + `COPY` + `CMD` i shell form). Volume-eksperiment lykkedes (container `med` havde `data-volume` monteret). Punkter: brugte `ubuntu` i stedet for `alpine` (177MB mod 13.6MB), ingen version-tag, shell form i stedet for exec form i `CMD`, imaget hedder `besked-container`, selvom det er et image (image/container-forveksling igen?).
- Repoet indeholder lige nu kun `README.md`, en tom `.gitignore` og `.idea/`.
