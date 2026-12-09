# SIGEM Landing

Landing pública do **SIGEM (Sistema Integrado de Gestão Empresarial Modular)**, o ERP modular da SyncForge para pequenas e médias empresas. Repositório de uso interno, submódulo `landing/` do repo agregador [SIGEM](https://github.com/Syncforge-Company/SIGEM).

**Stack:** Next.js 16 · React 19 · Tailwind CSS 4 · shadcn/ui (Base UI) · Motion · Lucide

> **Status:** no ar na Vercel.
> - **Página:** única, com a contagem "Em breve" até 23/11/2026, o formulário "Avise-me no lançamento" e o protótipo HTML da tela de módulos.
> - **Preços:** os dos pacotes ainda não foram definidos (`precoMensal: null`).

## Rodando localmente

Pré-requisitos: Node 24 e pnpm 11.

```bash
git clone --recurse-submodules https://github.com/Syncforge-Company/SIGEM.git
cd SIGEM/landing
cp .env.example .env.local
pnpm install
pnpm dev
```

A landing abre em http://localhost:3002. O app usa a 3000 e a API a 8080. Para testar o "Avise-me no lançamento", suba a API (`cd ../api && ./mvnw spring-boot:run`): ela já libera a origem da landing no CORS (`LANDING_URL`).

## Comandos

```bash
pnpm dev                   # servidor de desenvolvimento (porta 3002)
pnpm build                 # build de produção
pnpm start                 # serve o build
pnpm lint                  # eslint
pnpm exec tsc --noEmit     # checagem de tipos
pnpm dlx shadcn@latest add <componente>   # novo componente em components/ui
```

## Variáveis de ambiente

Em desenvolvimento ficam no `.env.local` (copiado do `.env.example`). Os valores da Vercel por ambiente estão em `.env.development.example` (Preview) e `.env.production.example` (Production); veja "Branches e deploy". Variáveis `NEXT_PUBLIC_*` entram no build: mudar exige novo deploy.

| Variável | Obrigatória | Padrão | Uso |
|---|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | em produção | `http://localhost:3002` | Base do canonical, das imagens de compartilhamento, do `robots.txt` e do `sitemap.xml` |
| `NEXT_PUBLIC_APP_URL` | sim | mesmo domínio da landing | Destino dos links de login e cadastro (SIGEM-app) |
| `NEXT_PUBLIC_API_URL` | sim | | SIGEM-api, usada pelo formulário de aviso (`http://localhost:8080` em dev). Na API, a origem da landing precisa estar em `LANDING_URL` |
| `NEXT_PUBLIC_LAUNCH_COUNTDOWN_ENABLED` | não | ligada | Só `false` desliga a contagem "Em breve" |

## Estrutura

```
public/
├── landing/syncforge-logo.png          # logo do rodapé
└── prototypes/Tela de módulos-html/    # protótipo exportado da tela de módulos (referência de design)
src/
├── app/
│   ├── layout.tsx  globals.css         # metadados, fonte DM Sans e tokens da marca (ink, brand, surface, highlight…)
│   ├── page.tsx                        # monta as seções
│   ├── components/                     # Magic UI copiada (feixes, digitação, lista, contador, Safari, iPhone) e peças da landing
│   ├── sections/                       # uma seção da página por arquivo
│   ├── utils/                          # constants (textos, planos, FAQ, SEO), api, functions, types, fonts, marca
│   └── opengraph-image, icon, robots, sitemap, manifest   # arquivos gerados pelo Next
├── components/ui/                      # shadcn (Base UI): button, accordion, dialog, input, label
└── lib/utils.ts                        # cn
```

- **Protótipo:** o de `public/prototypes` é referência de design, não código. Para ver, sirva a pasta (`python3 -m http.server`) e abra `Main.dc.html`.
- **SEO:** metadados, JSON-LD e o FAQ saem de `utils/constants.ts`. Editar o FAQ atualiza os dados estruturados.

## Padrões

A landing segue os padrões do [SIGEM-app](https://github.com/Syncforge-Company/SIGEM-app) (`docs/code-standards.md` e `docs/decisions.md` de lá). As regras de módulos, master-detail e `DataTable` não se aplicam aqui.

- **Estilo:** só tokens do tema, sem cor hex no JSX.
- **Componentes:** `export default` só em `page.tsx` e `layout.tsx`, e Server Component por padrão. `components/ui` é Base UI: composição com `render`, não `asChild`.
- **Textos:** em pt-BR, em `utils/constants.ts`. Não afirme que o SIGEM faz algo que ainda não existe.
- **SEO:** um único `h1`, o do hero.
- **Git:** commits em inglês, Conventional Commits (`feat(landing): add pricing toggle`).

## Branches e deploy

| Ambiente | Branch | Na Vercel | Contagem "Em breve" | Para quê |
|---|---|---|---|---|
| Produção | `main` | Production | Ligada (`true`) | Site público |
| Desenvolvimento e homologação | `dev` (e previews de PR) | Preview, com endereço fixo para a `dev` | Desligada (`false`) | Trabalhar no layout e a Alessandra testar antes de ir para produção |
| Local | qualquer | `.env.local` | Desligada (`false`) | `pnpm dev` |

**Fluxo:** `feature` → PR para `dev` (homologação, a Alessandra testa) → depois do OK, PR de `dev` para `main` (produção). Correção urgente sai da `main` e volta para a `dev`.

**Variáveis por ambiente:** cada ambiente tem um arquivo de exemplo, só de referência (o Next não carrega esses arquivos):

- `.env.example` → copie para `.env.local` (desenvolvimento local);
- `.env.development.example` → Vercel, ambiente **Preview** (vale para a `dev` e os previews de PR);
- `.env.production.example` → Vercel, ambiente **Production**.

`NEXT_PUBLIC_LAUNCH_COUNTDOWN_ENABLED=false` mostra a landing direto. Qualquer outro valor, ou a variável ausente, mantém a contagem ligada: esquecer a variável em produção nunca expõe o site antes do lançamento. Variáveis `NEXT_PUBLIC_*` entram no build, então mudar o valor na Vercel exige um novo deploy.

**Endereço da homologação:** em Vercel → Settings → Domains, adicione um domínio (ex.: `dev.sigem…` ou um `*.vercel.app`) e associe-o à branch `dev` (Git Branch). Esse é o link da Alessandra; use-o em `NEXT_PUBLIC_SITE_URL` da dev e em `LANDING_URL` da API de homologação.

## Documentação

- [`CLAUDE.md`](CLAUDE.md): resumo para o Claude Code, com ambientes, SEO e o formulário de aviso.
- Padrões de código e decisões: os do [SIGEM-app](https://github.com/Syncforge-Company/SIGEM-app) (`docs/code-standards.md`, `docs/decisions.md`).
