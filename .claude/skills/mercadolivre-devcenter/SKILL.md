---
name: mercadolivre-devcenter
description: Use when creating or configuring an application in the Mercado Livre DevCenter, obtaining or refreshing OAuth access tokens, calling api.mercadolibre.com, or diagnosing 403/invalid_grant errors in this project's Mercado Livre data provider.
---

# Mercado Livre DevCenter (resumo)

Resumo, feito em 2026-12-17, da documentação oficial em `developers.mercadolivre.com.br`. A documentação muda: confira a página oficial antes de depender de um detalhe. Nunca coloque `Client Secret`, tokens ou refresh tokens no repositório (ele é público).

Fontes: `/pt-br/crie-uma-aplicacao-no-mercado-livre`, `/pt_br/autenticacao-e-autorizacao`, `/pt-br/obtencao-do-access-token`, `/pt-br/configuracao-ou-requisitos-previos`, `/erro-403`.

## O que a API é (e o que não é)

- Foco: vendedores administrarem as próprias contas. APIs de compras e de afiliados estão **indisponíveis no momento**.
- A busca pública `GET /sites/MLB/search` **não aparece nesses documentos**. Sem autenticação ela responde 403 (verificado). Não se sabe se um token resolve: testar com Bearer antes de assumir. Se continuar 403, só o provedor de dados de exemplo funciona.

## Criar a aplicação

1. Entrar no DevCenter do país (Brasil) e abrir **Minhas aplicações** > **Criar nova aplicação**.
2. Campos (os com `*` são obrigatórios): nome, nome curto, descrição, propósito (pessoal, negócios, social/filantrópico, outro), faixa de usuários, uso previsto, "o que o app fará" (até 200 caracteres, quanto mais claro maior a chance de aprovação), link de demonstração.
3. Marcar **É aplicativo de teste** quando for o caso (usar a conta produtiva; usuários de teste não criam aplicações).
4. Aceitar os termos, passar a verificação de segurança e enviar.
5. Cadastrar pelo menos uma **Redirect URI**. Pode ser uma URL de teste, mesmo que não exista, mas precisa ser idêntica à usada nos passos seguintes e sem partes variáveis. Preferir HTTPS.
6. Recebe-se **Client ID (APP ID)** e **Client Secret**.

Regras: no máximo 5 aplicações por usuário (contam bloqueadas e de teste; apps de MCP não contam). Depois de enviada, fica "pending for review" por até 3 dias úteis; nesse período login e emissão de tokens retornam erro. Se rejeitada, o motivo não é informado.

Scopes aceitos: `offline_access`, `read`, `write`. Para este projeto (só leitura): `read` + `offline_access` (o `offline_access` fornece o refresh token).

## Obter o token (Authorization Code, no servidor)

1. Logado no navegador com a conta administradora do app (operador/colaborador gera `invalid_operator_user_id`), abrir:
   `https://auth.mercadolivre.com.br/authorization?response_type=code&client_id=$APP_ID&redirect_uri=$REDIRECT_URI` (opcional: `&scope=read%20offline_access`, `&state=<aleatório>`; com PKCE, `code_challenge` e `code_challenge_method=S256`).
2. Após autorizar, o navegador volta a `REDIRECT_URI?code=...&state=...`. O Mercado Livre **não valida** o `state`: confira no app.
3. Trocar o code (POST, parâmetros no **corpo**, não na querystring):
   `POST https://api.mercadolibre.com/oauth/token` com `content-type: application/x-www-form-urlencoded` e `grant_type=authorization_code`, `client_id`, `client_secret`, `code`, `redirect_uri` (e `code_verifier` se PKCE).
4. Resposta: `access_token`, `token_type`, `expires_in: 21600` (6 h), `scope`, `user_id`, `refresh_token`.
5. Enviar o token sempre no header: `Authorization: Bearer <access_token>`, nunca na URL.
6. Teste: `GET https://api.mercadolibre.com/users/me` deve dar 200.

## Renovar (refresh token)

`POST /oauth/token` com `grant_type=refresh_token`, `client_id`, `client_secret`, `refresh_token`. A resposta traz novo access token (mais 6 h) **e um novo refresh_token que substitui o anterior**.

- Só o último refresh_token gerado é aceito; é de uso único e vale só para o `client_id` dele.
- Expira em 6 meses (depois, refazer o fluxo de autorização).
- Implicação de design: o servidor precisa **persistir** o refresh token novo a cada renovação (variável de ambiente não serve). Renovar só quando o access token expirar.

O que invalida um token antes da hora: troca de senha, atualização do Client Secret, revogação de permissões, 4 meses sem nenhuma chamada à API, encerramento de sessões por fraude.

## Erros

| Erro | Significado |
| --- | --- |
| `invalid_client` | client_id e/ou client_secret inválidos |
| `invalid_grant` (400) | code ou refresh_token inválido, expirado, revogado ou já usado; redirect_uri diferente; vendedor com dados pendentes |
| `invalid_scope` | escopo inválido ou mal formatado |
| `invalid_request` | parâmetro ausente, duplicado ou requisição mal formada |
| `unsupported_grant_type` | só `authorization_code` ou `refresh_token` |
| `forbidden` (403) | token de outro usuário, IP bloqueado ou scopes faltando |
| `local_rate_limited` (429) | excesso de requisições; tentar de novo em alguns segundos |
| `unauthorized_client` | o app não tem grant com o usuário |
| `unauthorized_application` | app bloqueado |
| `invalid_operator_user_id` | login feito por operador, não pelo administrador |

## 403: checklist

App bloqueado ou desabilitado; permissões do usuário e do app para o recurso; usuário ativo; IP de origem na lista permitida do app; scopes habilitados no DevCenter; usar o token do **dono** da informação (um token por usuário); usuário com validação de dados concluída. No fluxo de autorização, o 403 também ocorre se o usuário não acessa o domínio do Mercado Livre do país.

## Boas práticas

Depois do primeiro teste com a conta real, usar um **usuário de teste** para evitar movimentações e cobranças. Documentação em inglês traz "APP ID" no `client_secret` da renovação: o correto é a Secret Key.
