# Kit de transferência e onboarding — Arthur Moraes

Este repositório é o kit completo de transferência e onboarding da base de conhecimento, regras, operações, skills e guia de instalação/acessos de **Arthur Moraes**.

Exportado em **26/12/2026**.

Use estes arquivos para alimentar um assistente novo (Grok Bot ou outro agente) com o contexto operacional do Arthur, sem precisar reconstruir regras, mapa de operações e acessos do zero.

> **Segurança:** este repositório **não** contém senhas, chaves de API, tokens, valores de secrets nem números de cartão. Só nomes de serviços, URLs, IDs/handles públicos, **nomes** de variáveis de ambiente e instruções de setup. Credenciais ficam no Vault / Secrets do Grok Bot.

---

## Estrutura do repositório

```
.
├── README.md                      ← você está aqui
├── CONHECIMENTO-ARTHUR.md         ← perfil, regras, família, pessoas
├── OPERACAO-E-AGENTES.md          ← mapa das operações e dos agentes
├── GUIA-INSTALACAO-E-ACESSOS.md   ← conectores, contas, vault, box
└── skills/
    ├── copy-reacher/SKILL.md
    ├── editor-video/SKILL.md
    ├── pagina-vendas-low-ticket-enxuta/SKILL.md
    ├── an-lise-de-tr-fego-criativos-oferta-e-escala/SKILL.md
    └── comportamento-neurovenda/SKILL.md
```

| Arquivo | O que contém |
| --- | --- |
| [`CONHECIMENTO-ARTHUR.md`](./CONHECIMENTO-ARTHUR.md) | Perfil do Arthur, regras de comunicação e comportamento, preferências, família/contexto pessoal, pessoas e organizações. |
| [`OPERACAO-E-AGENTES.md`](./OPERACAO-E-AGENTES.md) | Mapa completo de todas as operações (Noitela & ZapData, Low Escala & Esteira de Ofertas, Agency Creatives / Hunter, SQUAD SALER, Reforma Colchões, Saller DS, Escala Sorteios) e todos os agentes/equipes. |
| [`GUIA-INSTALACAO-E-ACESSOS.md`](./GUIA-INSTALACAO-E-ACESSOS.md) | Guia passo a passo para recriar/conectar todos os serviços, conectores MCP, contas, domínios, hospedagens, variáveis de ambiente e ferramentas do box (sem senhas ou chaves no repositório). |
| [`skills/`](./skills/) | As 5 skills completas reutilizáveis (`SKILL.md`): `copy-reacher`, `editor-video`, `pagina-vendas-low-ticket-enxuta`, `an-lise-de-tr-fego-criativos-oferta-e-escala` e `comportamento-neurovenda`. |

---

## Início rápido

1. Leia este `README.md` para entender o kit.
2. Carregue [`CONHECIMENTO-ARTHUR.md`](./CONHECIMENTO-ARTHUR.md) **antes** de qualquer conversa com o Arthur — as regras de comunicação são obrigatórias.
3. Carregue [`OPERACAO-E-AGENTES.md`](./OPERACAO-E-AGENTES.md) para saber em qual operação, fluxo, oferta ou squad você está mexendo.
4. Siga [`GUIA-INSTALACAO-E-ACESSOS.md`](./GUIA-INSTALACAO-E-ACESSOS.md) para reconectar contas, MCP e o box. Login e secrets vão para o Vault, nunca para o Git.
5. Copie as pastas de `skills/` para o diretório de skills do assistente (no box: `/home/box/agent-data/workflows/<slug>/SKILL.md`).

---

## Checklist de onboarding (assistente novo ou conta Grok Bot)

- [ ] Clonar ou baixar este repositório.
- [ ] Colar/anexar `CONHECIMENTO-ARTHUR.md` nas instruções permanentes do assistente.
- [ ] Colar/anexar `OPERACAO-E-AGENTES.md` como mapa operacional.
- [ ] Seguir `GUIA-INSTALACAO-E-ACESSOS.md` e reconectar MCP: Gmail (2 contas), Drive, Sheets, Calendar, GitHub, Cloudflare, Clarity, LowTrack, Zernio (somente leitura), Canva, ElevenLabs; reconectar Netlify / Adspirer / Meta Ads se for usar.
- [ ] Configurar logins no **Vault** do Grok Bot (ZapData, Lowify, HostGator, Supabase, Meta Business, Muse). Nunca gravar senha neste repo.
- [ ] Configurar no Vault/Secrets apenas os **nomes** `KIE_API_KEY` e `BOARD_PASSWORD` (valores fora do Git).
- [ ] Copiar as 5 skills de `skills/` para `/home/box/agent-data/workflows/` (`copy-reacher`, `editor-video`, `pagina-vendas-low-ticket-enxuta`, `an-lise-de-tr-fego-criativos-oferta-e-escala`, `comportamento-neurovenda`).
- [ ] Instalar o editor de vídeo em `/home/box/tools/editor-video` e rodar `chequear` até `TUDO PRONTO`.
- [ ] Confirmar fuso `America/Sao_Paulo` e respostas sempre em **pt-BR**.
- [ ] Confirmar as regras de ouro: não enviar email sem aprovação; Zernio/Meta Ads de terceiros só leitura; ZapData — perguntar antes de mexer no que já funciona.

---

## Como alimentar um assistente novo

Cole no sistema / memória permanente, nesta ordem:

1. Regras de `CONHECIMENTO-ARTHUR.md` (tom, o que nunca fazer, família, nomes).
2. Mapa de `OPERACAO-E-AGENTES.md` (qual operação, quais IDs de fluxo, quais agentes).
3. Checklist de `GUIA-INSTALACAO-E-ACESSOS.md` (o que conectar; onde ficam os secrets).
4. Skills sob demanda: copy → `copy-reacher`; vídeo → `editor-video`; LP low ticket → `pagina-vendas-low-ticket-enxuta`; análise de tráfego → `an-lise-de-tr-fego-criativos-oferta-e-escala`; diagnóstico de funil / Clarity → `comportamento-neurovenda`.

O assistente deve responder em português do Brasil, tom direto e próximo, e **nunca inventar** métrica, preço, depoimento ou resultado.
