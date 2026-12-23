# Sitos — páginas estáticas

Arquivos estáticos da landing, política de privacidade e painel para publicação no projeto Cloudflare Pages de staging aprovado (`sitos-staging`).

## Estrutura

- `index.html` — landing em `/`
- `privacidade/index.html` — política em `/privacidade`
- `dashboard/index.html` — painel em `/dashboard`
- `static/` — CSS e JavaScript sem terceiros
- `beneficios/planilha-gastos-v1.csv` — planilha pública
- `_headers` — cabeçalhos do projeto Pages

## HSTS

`_headers` aplica somente no escopo do projeto Pages:

```text
/*
  Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Não habilite HSTS na zona Cloudflare `sitos.digital`: a zona contém CNAMEs de e-mail (`autoconfig`, `autodiscover`, DKIM) que não devem ser cobertos. O deploy de staging usa branch `staging`; produção permanece bloqueada até o gate SIT-18.

## Deploy de staging

```bash
npx wrangler pages deploy . --project-name sitos-staging --branch staging
```

A publicação criar/atualizar o projeto Pages e validar o cabeçalho após o deploy. Nenhum segredo deve ser gravado neste repositório.
