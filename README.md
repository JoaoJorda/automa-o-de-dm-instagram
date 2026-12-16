# Automação de DM Instagram (InstaDesbloqMe)

> 📦 **Template da biblioteca do João.** Projeto copiado (remix) no Lovable e guardado pra reaproveitar. Ainda não foi adaptado pra um cliente.

Automação de Instagram no estilo ManyChat: quando alguém comenta num post com uma palavra-chave ou manda uma DM, o sistema responde sozinho no direct. A conexão com o Instagram é feita pela API da Zernio.

**Editor no Lovable:** https://lovable.dev/projects/c3e8d0fd-74cd-4fe0-909c-42d89ef6abee
**Categoria:** Marketing, conteúdo e anúncios

## O que ele já faz

- Automações por gatilho: comentário em post (um post específico ou todos) ou DM, filtrando por palavras-chave, com resposta privada ao comentário (private reply) e mensagem no direct
- Flows com várias etapas montados num editor visual (React Flow), com sessão de conversa por contato
- Templates prontos, logs de execução e dashboard com estatísticas
- Recebe eventos da Zernio por webhook (`/api/webhooks/zernio/$token`) e pode repassar pra um webhook de saída (ex.: n8n)
- Chave da Zernio guardada criptografada, geração de API keys próprias e endpoint público de métricas
- Página de ajuda com primeiros passos, boas práticas e solução de problemas

## Telas principais

| Rota | Tela |
|---|---|
| `/dashboard` | Visão geral |
| `/automations` | Automações (criar e editar) |
| `/flows` | Flows (editor visual) |
| `/templates` | Templates |
| `/logs` | Logs |
| `/settings` | Configurações (Zernio, Instagram, webhook, API keys) |
| `/help` | Ajuda |

## Integrações e stack

TanStack Start (React, roda em Cloudflare Workers) + Tailwind + shadcn/ui, Supabase (Auth e banco) com server functions no lugar de edge functions. API da Zernio pro Instagram e webhook de saída opcional.
Tabelas usadas no código: `automations`, `flows`, `flow_sessions`, `automation_logs`, `webhook_events`, `user_settings`, `api_keys`, `app_secrets`, `profiles`.

## Pra que dá pra usar

- "Comenta QUERO que eu te mando o link" pra infoprodutores e lançamentos
- Captação de leads no Instagram de clínicas de estética e imobiliárias, mandando o contato pro WhatsApp ou pro n8n pelo webhook de saída
- Serviço de automação de Instagram vendido junto com os agentes de WhatsApp da consultoria

## O que falta pra virar produto

- Ter conta na Zernio com o Instagram conectado e configurar `ZERNIO_API_BASE` (opcional) e `INSTAREPLY_ENCRYPTION_KEY`
- O repo não tem a pasta `supabase/migrations`. As tabelas existem só no banco do projeto original, então num remix ou novo Supabase precisa recriar o schema
- O `CLAUDE.md` do repo cita outro projeto do Lovable (`701ac288...`, "InstaDesbloqMe"). Confirmar qual é o projeto certo antes de mexer
- O prompt original era só "crie um projeto totalmente em branco", então não tem especificação guardada

## Como rodar localmente

```sh
git clone https://github.com/JoaoJorda/automa-o-de-dm-instagram.git
cd automa-o-de-dm-instagram
npm i
npm run dev
```

---

Projeto criado no [Lovable](https://lovable.dev). Tudo que é alterado no Lovable vira commit aqui, e o que for enviado pra `main` no GitHub volta pro Lovable.
