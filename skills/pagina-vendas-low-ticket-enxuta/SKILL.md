---
name: pagina-vendas-low-ticket-enxuta
description: >-
  Use ao montar ou refazer uma página de vendas de produto digital low ticket
  (infoproduto de R$10 a R$27): o modelo aprovado de página curta, mobile-first,
  com título grande e pouco texto.
---
# Página de vendas low ticket enxuta (modelo aprovado)

O modelo foi aprovado pelo dono depois que a primeira versão saiu longa demais. A regra é ter menos informação, ir direto ao ponto e usar títulos grandes.

## Regras de estilo
- Mobile-first: desenhar para 390px de largura. Sem rolagem lateral. CTAs ocupando a largura toda, com uns 60px de altura. Parágrafos de 1 a 2 linhas.
- Tamanho: a página inteira com uns 6.000–7.000px de altura a 390px. Se passar muito disso, cortar.
- Título grande, por exemplo `h1{font-size:clamp(32px,9vw,46px)}` e `h2{font-size:clamp(26px,7.2vw,34px)}`, com `text-wrap:balance`.
- Fonte moderna hospedada junto com a página. Exemplo aprovado: Bricolage Grotesque nos títulos e Manrope no texto.
- NENHUM emoji, nem em selo ou label. Usar ícones SVG inline (Lucide).
- Seções alternando um fundo escuro e um claro (exemplo: navy #17203A e creme #FAF5EA), com uma cor de destaque para os CTAs e um dourado para selos e destaques do plano maior. Cantos arredondados de uns 18px.
- Sem textos de apoio redundantes embaixo do título. Na dúvida, apagar.
- Nunca inventar depoimentos. Deixar a seção escondida (`MOSTRAR_DEPOIMENTOS=false`) até existirem depoimentos reais.

## Estrutura (nesta ordem)
1. Barra de topo fixa com uma linha de urgência ou data.
2. Hero: título grande, foto do produto e, logo abaixo, uma amostra quando existir (por exemplo um player de áudio próprio). Depois 3 pontos com ícone, o CTA grande e uma linha pequena com o preço inicial e a garantia.
3. O que é: 2 parágrafos curtos e uma faixa de 4 fotos para deslizar (nada de galeria grande).
4. Como funciona: 3 passos com ícone.
5. O que vem: lista compacta de uns 6 itens com ícone, mais um box destacado "Só no plano maior".
6. Planos: o plano barato PRIMEIRO, card menor e sem foto. O plano maior em seguida, com foto e selo "Recomendado". Embaixo, uma linha com 3 pontos de confiança.
7. Garantia: selo e 2 linhas.
8. FAQ com 4 a 5 perguntas, em acordeão.
9. CTA final e rodapé: nome do produto e email de suporte em mailto. Só incluir CNPJ ou nome de marca se o dono fornecer.

## Funil e técnica
- Pop-up ao clicar no plano barato, oferecendo o plano maior com desconto. "Sim" leva ao checkout do maior com desconto, "Não" leva ao checkout do barato. Mostrar só uma vez por sessão.
- Links de checkout num objeto CONFIG no topo do JS. Repassar UTMs e fbclid para o checkout.
- Espaços de foto ainda sem imagem: caixa tracejada com o nome do arquivo (por exemplo img/hero.jpg), que vira a foto sozinha quando o arquivo aparecer. Listar os nomes em img/LEIA-ME.txt.
- Scripts de rastreamento só os que o dono pedir, num espaço marcado no head.
- Testar a 390px e no desktop com Chrome headless e tirar prints. Conferir com curl que tudo responde 200.

## Referência
O primeiro exemplo aprovado foi a página da OF08 "Diário do Papai Noel", em /workspace/lowticket/papai-noel/site/ (index.html, css/style.css, js/app.js). Copiar a estrutura e o CSS dela como ponto de partida.
