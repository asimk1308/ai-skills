# Shopify App Deploy — Windsurf Rules

Paste this into your Windsurf global rules or project `.windsurfrules` file.

---

When the user says "build a Shopify app", "deploy my Shopify app", "create a new Shopify app", or asks to set up Railway for a Shopify project, follow this exact runbook. Every step reflects hard-won lessons from a real production Shopify app (DynaPrice).

## Phase 0 — Gather Inputs

Confirm before starting:
1. App name
2. Shopify Partner login: `shopify auth whoami`
3. Railway login: `railway whoami`
4. GitHub repo exists? If not: `gh repo create`

---

## Phase 1 — Scaffold

```bash
shopify app create remix --name <app-name>
cd <app-name>
rm -f package-lock.json
corepack enable && corepack prepare pnpm@9 --activate
pnpm import
```

---

## Phase 2 — Critical Files

### pnpm.yaml (project root — REQUIRED)
```yaml
onlyBuiltDependencies:
  - "@parcel/watcher"
  - "@prisma/client"
  - "@prisma/engines"
  - esbuild
  - msgpackr-extract
  - prisma
  - unrs-resolver
```

### .npmrc
```
engine-strict=true
@shopify:registry=https://registry.npmjs.org
shamefully-hoist=true
```

### Dockerfile
```dockerfile
FROM node:22-alpine
RUN apk add --no-cache openssl
WORKDIR /app
RUN corepack enable && corepack prepare pnpm@9 --activate
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml pnpm.yaml ./
RUN pnpm install --no-frozen-lockfile
COPY . .
RUN npx prisma generate
RUN pnpm run build
ENV NODE_ENV=production
ENV PORT=3000
EXPOSE 3000
CMD ["sh", "-c", "npx prisma db push --skip-generate && pnpm run start"]
```

---

## Phase 3 — Prisma

```bash
pnpm add @prisma/client && pnpm add -D prisma
npx prisma init
```

Add to `prisma/schema.prisma`:
```prisma
model Session {
  id          String    @id
  shop        String
  state       String
  isOnline    Boolean   @default(false)
  scope       String?
  expires     DateTime?
  accessToken String
  userId      BigInt?
}
```

---

## Phase 4 — Railway

```bash
railway login
railway init
railway add --database postgres
railway link
railway domain   # note the URL
```

---

## Phase 5 — Env Vars

```bash
railway variables set \
  SHOPIFY_API_KEY="..." \
  SHOPIFY_API_SECRET="..." \
  SHOPIFY_APP_URL="https://<app>-production.up.railway.app" \
  SCOPES="read_products,write_products,read_orders,read_customers" \
  SHOPIFY_EMBEDDED="true" \
  NODE_ENV="production" \
  PORT="3000"
```

---

## Phase 6 — shopify.app.toml

```toml
application_url = "https://<app>-production.up.railway.app"
embedded = true
[auth]
redirect_urls = ["https://<app>-production.up.railway.app/auth/callback"]
```

---

## Phase 7 — Auth Fix (Critical)

In `app/routes/app._index.tsx`, forward ALL query params to onboarding redirect:

```typescript
if (!shop?.onboardingCompleted) {
  const url = new URL(request.url);
  return redirect(`/app/onboarding?${url.searchParams.toString()}`);
}
```

Without this, `id_token` and `session` params are lost and OAuth loops forever.

---

## Phase 8 — Deploy

```bash
git add . && git commit -m "feat: initial Shopify app" && git push origin main
railway logs --service <name> --lines 50
```

---

## Phase 9 — Sync Shopify URLs

```bash
shopify app deploy --allow-updates
```

---

## Phase 10 — Verify

Open: `https://<app>-production.up.railway.app/auth?shop=<store>.myshopify.com`

---

## Error Reference

| Error | Fix |
|---|---|
| `Exit handler never called!` | Switch to pnpm (npm OOM) |
| `ERR_PNPM_IGNORED_BUILDS` | Add `pnpm.yaml` |
| `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH` | Use `--no-frozen-lockfile` |
| `No resume URL` | Forward all query params in redirects |
| `admin.shopify.com refused to connect` | Uninstall old dev install, reinstall via OAuth URL |
| Blank app in Shopify admin | Run `shopify app deploy --allow-updates` |
