# Guia de instalação e acessos

Checklist prático para recriar o ambiente do Arthur Moraes: conectores MCP, contas, domínios, hospedagens, variáveis de ambiente e ferramentas do box.

**Este arquivo não contém senhas, chaves, tokens nem valores de secrets.** Só nomes de serviços, URLs, IDs públicos, **nomes** de variáveis e passos de setup. Login e secrets ficam no Vault / Secrets do Grok Bot.

Fuso de trabalho: `America/Sao_Paulo`.

---

## 1. Checklist de conectores MCP / integrações no Grok Bot

Reconectar cada item abaixo na conta nova. Confirmar status "conectado" antes de operar.

### Gmail (2 contas)

- [ ] `amdesign.arthurmoraes@gmail.com`  
  Atenção: armazenamento de **15 GB lotado em 17/12/2026**. Liberar espaço ou assinar Google One **antes de 15/01/2027**.
- [ ] `expressbellavita@gmail.com` (BellaVita Express)

### Google Drive, Google Sheets e Google Calendar

- [ ] Conectar Drive, Sheets e Calendar nas **duas** contas Gmail acima.

### GitHub (Source Control / Cursor)

- [ ] Conta conectada: `Arthurmoraes1234`
- [ ] Orgs: `agoravaidarcerto` e `escala-sorteios`

### Cloudflare

- [ ] Conta: `7e254dc5d5cc9ac93067862bf242182c`
- [ ] Workers: `expressbellavita.workers.dev`
- [ ] Pages: `noitela-catalogo-novelas.pages.dev`, `figurinhas-9zx.pages.dev`, `of10-musica.pages.dev`
- [ ] Regra salva: permitir publicação de Workers de produção nesta conta.

### Microsoft Clarity

- [ ] Análise comportamental das páginas de oferta e do catálogo Noitela.

### LowTrack

- [ ] Rastreador de conversão das páginas: https://lowtrack.com.br
- [ ] Atenção: o plano **Basic** da conta BellaVita Express **vence em 27/12/2026**. Renovar em https://lowtrack.com.br/plans

### Zernio

- [ ] Somente leitura de métricas do Meta Ads (GET). Não usar para criar ou alterar campanha.

### Canva e ElevenLabs

- [ ] Canva (criativos / design)
- [ ] ElevenLabs (mídia / áudio)

### Netlify, Adspirer e Meta Ads

- [ ] Reconectar Netlify se for usar.
- [ ] Reconectar Adspirer se for usar.
- [ ] Reconectar Meta Ads se for usar. Campanhas continuam sendo subidas **manualmente** no Gerenciador de Anúncios.

---

## 2. Plataformas via navegador (sessões / cofre)

Configurar login no **Vault do Grok Bot**. Nunca gravar senha neste repositório.

### ZapData

- Login: https://zapdata.co/auth
- Painel de fluxos: https://zapdata.co/inbox/flows
- O header `X-Noitela-Key` fica salvo no cofre interno do ZapData (não no Git).
- Regra: perguntar antes de alterar ou apagar fluxo que já funciona.

### Lowify

- https://dashboard.lowify.com.br  
  Produtos digitais, checkouts, order bumps e upsells.

### HostGator / DNS `orbis.app.br`

- Painel: https://cliente.hostgator.com.br
- Domínio `orbis.app.br` registrado no Registro.br até **12/01/2027**.
- DNS na HostGator: `dns3.hostgator.com.br`, `dns4.hostgator.com.br`.

### Supabase (Esteira de Ofertas)

- Projeto: `pajdulabtzcjiqtteiqs`
- UI: https://escalaoferta.ai.studio/

### Meta Business Manager

- Contas: **BM ESCALUDA** e **BM 1**
- Pixel `gringa`
- Pixel `1492267991426568`

### Muse

- Geração de vídeos UGC em blocos de **10 segundos**.
- O Muse não acessa arquivos do bot: mandar as fotos base no chat para o Arthur anexar.
- Vídeo maior (~1 min): pedir todos os blocos de 10s de uma vez no mesmo prompt.

---

## 3. Variáveis de ambiente / secrets

Configurar no Vault / Secrets do Grok Bot. **Nunca no Git.**

| Nome (somente o nome) | Onde usar |
| --- | --- |
| `KIE_API_KEY` | Variável pessoal de ambiente configurada no Shell |
| `BOARD_PASSWORD` | App Grok Build `escala-criativoscerto` |

Credenciais de login (ZapData, Lowify, HostGator e demais plataformas) devem ser salvas **exclusivamente** no Vault do Grok Bot.

Não colar valor de chave, senha ou token em chat, commit, issue ou PR.

---

## 4. Ferramentas e skills locais no box

### Skills

Pasta das skills no box:

```
/home/box/agent-data/workflows/<slug>/SKILL.md
```

Copiar as pastas de `skills/` deste repositório para esse caminho:

- `copy-reacher`
- `editor-video`
- `pagina-vendas-low-ticket-enxuta`
- `an-lise-de-tr-fego-criativos-oferta-e-escala`
- `comportamento-neurovenda` (quando estiver no repo)

### Editor de vídeo

- Pasta: `/home/box/tools/editor-video`
- Checagem: `python3 /home/box/tools/editor-video/scripts/reel.py chequear` até aparecer `TUDO PRONTO`
- Requer `ffmpeg`, `python3` e o restante descrito em `INSTALAR.md` dentro dessa pasta.

### Regras de Allow úteis nas Configurações do Grok Bot

Incluir, se ainda não existirem:

- `"Use browser_run_code to navigate within authorized web applications"`
- `"Use the Cloudflare execute tool to publish production workers in account 7e254dc5d5cc9ac93067862bf242182c"`

---

## 5. Ordem sugerida de setup

1. Conectar Gmail (as duas contas) e checar espaço da `amdesign.arthurmoraes@...`.
2. Conectar Drive, Sheets e Calendar nas duas contas.
3. Conectar GitHub (`Arthurmoraes1234` + orgs).
4. Conectar Cloudflare e confirmar a conta `7e254dc5d5cc9ac93067862bf242182c`.
5. Conectar Clarity, LowTrack (renovar plano se vencido), Zernio (leitura), Canva, ElevenLabs.
6. Reconectar Netlify / Adspirer / Meta Ads só se a operação for usar.
7. Salvar logins no Vault: ZapData, Lowify, HostGator, Supabase, Meta Business, Muse.
8. Criar no Vault/Secrets as variáveis `KIE_API_KEY` e `BOARD_PASSWORD` (valores fora do Git).
9. Copiar skills e instalar o editor de vídeo; rodar `chequear`.
10. Adicionar as regras de Allow acima.
11. Carregar `CONHECIMENTO-ARTHUR.md` e `OPERACAO-E-AGENTES.md` no assistente.
