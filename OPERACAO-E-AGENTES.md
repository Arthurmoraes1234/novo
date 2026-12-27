# Operação e agentes

Mapa das operações, fluxos, ofertas e agentes do ecossistema de Arthur Moraes.

Regra transversal: **nunca inventar métrica, preço ou resultado**. ZapData: perguntar antes de mexer em fluxo que já funciona. Meta Ads / Zernio: terceiros só leitura; campanha sobe manualmente no Gerenciador.

---

## 1. Operação Noitela — filmes verticais e séries/novelas (WhatsApp + ZapData + catálogo)

- **Marca:** Noitela.
- **Catálogo de novelas:** https://noitela-catalogo-novelas.pages.dev/  
  Funil avaliado para público feminino 45+. Produto base: série única **R$ 5,99**.
- **Páginas anteriores / domínios:**
  - https://noitela.orbis.app.br
  - https://noitela.orbis.app.br/chat/ (Chat da Lu)
  - https://desejo.orbis.app.br (filme vertical, Lowify R$ 5,99)
  - https://receber-whatsapp.orbis.app.br (Meta Pixel `1492267991426568`)

### Modelo WhatsApp — "recebe primeiro, paga depois"

1. Envia o link primeiro.
2. Cobra **R$ 5,99** no Pix Mercado Pago.
3. Upsell: grupo VIP (**R$ 9,99/mês**).

Economia típica registrada: cerca de **R$ 1,50 por mensagem** (até R$ 2); cerca de **1 em 2** pagam; cerca de **4 em 10** pegam o upsell.

### ZapData

Painel de fluxos: https://zapdata.co/inbox/flows

**Regra de ouro:** perguntar antes de alterar ou apagar fluxo que já funciona.

#### Fluxo modelo em português — Serie Coroa

| Campo | Valor |
| --- | --- |
| Nome | Serie Coroa |
| ID | `6b4cc335-5ce5-4907-be71-192f7b46098b` |
| Status | Ativo |
| Conexão | SOU RICO |
| Gatilho | contém `coroa` |
| Etiqueta | `lead - coroa` |
| Pagamento | Mercado Pago PIX |
| Webhook | `POST https://noitela-assistir.expressbellavita.workers.dev/api/esperando-pagamento` |
| Header | `X-Noitela-Key` (valor no cofre interno do ZapData; **não** está neste repositório) |

#### Fluxo pós-pagamento — Pagamento

| Campo | Valor |
| --- | --- |
| Nome | Pagamento |
| ID | `6644071d-e7f8-42e4-ae67-35524691e212` |
| Status | Ativo |
| Gatilho | webhook global |
| Etiqueta | `Pago` |
| Bloco Venda | `{{event_value}}` PIX |

Textos em português atualizados em **25/12/2026**:

- *"Pagamento confirmado, amiga! ❤️ Seu filme já foi liberado pra sempre 🍿"*
- *"Muito obrigada, amiga! Qualquer coisa me chama por aqui 💕"*

#### Fluxos de upsell

- **Upssell** — Ativo, gatilho tag `Pago`.
- **Pagamento Upsell** — Ativo, gatilho tag `Upsell`, valor 10.

#### Fluxos em espanhol (removidos)

**El del mafioso** e **Flan México - Fluxo 1** foram deletados em **25/12/2026** a pedido do Arthur.

#### 10 fluxos anteriores clonados do Coroa

Preço **R$ 5,00**. Links em `noitela-assistir.expressbellavita.workers.dev/f/<slug>`.

| Novela | Slug | Observação |
| --- | --- | --- |
| Cowboy Bilionário | `cowboy` | |
| Queridinha do Bilionário | `menininha` | |
| Silêncio do Bilionário | `chefe` | |
| Mãe do Bilionário | `mãezinha` | |
| Mãe Chefe da Máfia | `chefona` | |
| Coroa na Poeira | `dorama` | |
| Amor Bilionário Secreto | `gatinha` | inativo |
| Três Reis da Máfia | `reis` | |
| Três Esposas Sereias | `sereias` | |
| Amor Sem Rédea | `rédea` | inativo |

#### 6 fluxos novos (25–26/12/2026)

R$ 5,99 nos textos e no Pix Mercado Pago. Envio só texto com link do catálogo. Webhook mantido. Salvos **Inativos**, aguardando ativação.

| Fluxo | ID | Gatilho | Tag | Link do catálogo |
| --- | --- | --- | --- | --- |
| Bruxa Gorda | `cbc8cff8-41f6-44c0-9f11-20fa44e894dd` | `bruxa` | `lead - bruxa` | https://noitela-catalogo-novelas.pages.dev/bruxa-gorda |
| Patrão Herdeiro | `656fad9b-e2d6-4351-8da0-10825e09b92c` | `herdeiro` | `lead - herdeiro` | https://noitela-catalogo-novelas.pages.dev/patrao-herdeiro |
| Gênio Sem-Teto | `9d6a3b02-ff35-4641-8427-f35c0875f421` | `gênio` | `lead - gênio` | https://noitela-catalogo-novelas.pages.dev/genio-sem-teto |
| Mãe Eu Sei os Segredos | `facb9a29-5a3c-4691-aa52-f4d1f9128d03` | `segredos` | `lead - segredos` | https://noitela-catalogo-novelas.pages.dev/mae-segredos |
| Amor Quatro Surpresas | `95b1dd1b-1722-4afd-b274-0cbb02856c87` | `surpresas` | `lead - surpresas` | https://noitela-catalogo-novelas.pages.dev/amor-quatro-surpresas |
| Rainha Prisão | `cc840695-889d-474e-8da5-5dde571f5df4` | `prisão` | `lead - prisão` | https://noitela-catalogo-novelas.pages.dev/rainha-prisao |

---

## 2. Operação Low Escala — infoprodutos low ticket (R$ 10–27)

Pivot em **17/11/2026**: de dropshipping físico global para infoprodutos digitais low ticket. Testes em torno de **R$ 20/criativo**, contra R$ 200–300 no drop.

### Esteira de Ofertas

- **UI:** https://escalaoferta.ai.studio/
- **Backend:** Supabase, projeto `pajdulabtzcjiqtteiqs`
- **Edge Functions:** `api-v1` e `zernio-sync`

Ofertas registradas:

| Código | Oferta | URL / nota |
| --- | --- | --- |
| OF02 | 50 Desenhos (tatuagem) | |
| OF03 | Desincha na Virada | https://desincha-na-virada.expressbellavita.workers.dev |
| OF04 | Máquina de Views GTA 6 | |
| OF05 | Questões Transpetro | |
| OF06 | María López | |
| OF07 | Magic Santa Message | |
| OF08 | Cartas / Diário do Papai Noel | |
| OF09 | Figurinhas Falantes | `figurinhas.orbis.app.br` |
| OF10 | Música | `musica.orbis.app.br` |

### Fluxo da esteira

1. **Bruno LT** minera diariamente às 9h.
2. Arthur aprova.
3. **Davi LT** faz raio-X comportamental / Clarity do funil concorrente (**sem comprar**).
4. Arthur escreve a copy da LP.
5. **Rafa / Erick DEV** sobe a página enxuta.
6. **Reacher** faz 3+ criativos em ângulos diferentes.
7. Arthur sobe o teste no Meta Ads (manual).
8. **Tony** analisa as métricas.

---

## 3. Outras operações e squads

### Agency Creatives (Hunter — prospecção)

Cold email para agências dos EUA e Canadá.

Planilha: https://docs.google.com/spreadsheets/d/12Ior4lzc0OkTX-ZQbMsrWZJHYIP-Ooxqdo0xpUKzOt8/edit

Regras de copy de cold email: ver `CONHECIMENTO-ARTHUR.md`. Nunca enviar sem aprovação do Arthur.

### SQUAD SALER (dropshipping)

| Nome | Papel |
| --- | --- |
| Marcos | Gestor |
| Bruno | Minerador |
| Diego | Caçador de criativos |
| Lucas | Copy |
| Pedro | Dev HTML |
| Vitor | Tráfego (manutenção) |
| Gabriel | Copy (manutenção) |
| Tony | ADS |

### Saller DS (Ana / Claudemir)

- 2 sessões WhatsApp Web.
- Máximo **10 mensagens/dia por conta**, às **14h** (evitar ban).
- Planilha: `Saller_DS_contatos.xlsx`.
- **Totalmente isolado** do time de dropshipping.

### Reforma Colchões (Humberto)

Arquitetura de squads Grok Bot + Supabase para reforma de colchões em Ilhota/SC.

- Ticket médio: cerca de **R$ 1.700**.
- Cerca de **60 leads/dia**.
- Entrega em **48h**.
- Humberto aprova pagamentos, descontos e reembolsos. Lucas (motorista) e Pedro (produção).

### Escala Sorteios (SORTEIO)

Projeto com Gustavo.

- Repositório: `escala-sorteios/sorteos-brasil`
- App: https://escala-criativoscerto.apps.grok.bot

---

## 4. Mapa de agentes do ecossistema

| Nome | Papel |
| --- | --- |
| Júlio | Gestor (nome principal do assistente) |
| Reacher | Copy |
| Tony | ADS |
| Davi | Comportamento |
| Davi LT | Análise de funil (Low Ticket) |
| Bruno LT | Minerador Low Ticket |
| Rafa | Dev Low Ticket |
| Leo | Gerente Low Escala |
| Hunter | Prospecção (Agency Creatives) |
| Ana | Saller DS (WhatsApp) |
| Marcos | Gestor — SQUAD SALER |
| Bruno | Minerador — SQUAD SALER |
| Diego | Caçador de criativos — SQUAD SALER |
| Lucas | Copy — SQUAD SALER |
| Pedro | Dev HTML — SQUAD SALER |
| Vitor | Tráfego manutenção — SQUAD SALER |
| Gabriel | Copy manutenção — SQUAD SALER |
| SORTEIO | Agente da operação Escala Sorteios |

Outros nomes que o Arthur usa para o assistente: Ana, Erick, Galo, Eric, Hunter, Antônio, Grok e Bruce. Nomes de agentes especialistas devem ser nomes pessoais de amigos, nunca rótulos genéricos de bot. Pré-alinhamento leve na criação; o Arthur alinha pessoalmente depois.
