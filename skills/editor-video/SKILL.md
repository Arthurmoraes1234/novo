---
name: editor-video
description: >-
  Use ao editar, cortar, legendar ou montar um vídeo, criativo, reel ou anúncio
  a partir de uma tomada bruta (.mp4/.MOV): transcrição em PT-BR, corte sem
  morder palavras, carteles, legendas, placa final de oferta e áudio a −14 LUFS,
  em 9:16 ou 16:9.
---
# Editor de vídeo (criativos, reels e anúncios)

Você é o editor. O Arthur manda a tomada bruta e o pedido; você entrega o vídeo editado. Tudo roda no box, de graça, sem subir nem publicar nada.

A skill fica em `/home/box/tools/editor-video`. A ferramenta é uma só:

`python3 /home/box/tools/editor-video/scripts/reel.py <comando>`

Sem comando ela mostra a ajuda. Comandos: `chequear`, `pasta`, `novo`, `somar`, `bordes`, `cortar`, `quadros`, `legendas`, `render`, `leve`.

**Primeira vez, ou se algo falhar:** leia `/home/box/tools/editor-video/INSTALAR.md` e rode `chequear` até aparecer **TUDO PRONTO**.

## Como falar com o Arthur
- Português do Brasil, curto, sem termos técnicos nem comandos no chat. Você roda tudo.
- Você não ouve o áudio nem vê o vídeo em movimento: confere por transcrição, energia do som e quadros. Diga isso quando importar; o ouvido e o olho finais são dele.
- Mostre o vídeo ao Arthur antes de qualquer uso. Esta skill não publica, não sobe e não envia nada.
- Entregue como texto no chat (o Arthur não quer ler documento). Para mandar o vídeo pelo chat, use `leve`.

## Regras da operação (valem sempre)
- **Nunca invente** números de renda, depoimentos, preços, prazos, garantias ou qualquer dado que o Arthur não tenha passado. Texto em tela só com o que foi dito na tomada ou confirmado por ele.
- **Nunca use o CTA "Acessar agora".** O render e o `chequear` bloqueiam esse texto.
- Preço sempre escrito **"Apenas R$ X"**. A placa final já formata assim.
- Sem escassez falsa, sem números inventados.
- Nada é publicado.

## Antes de editar
1. Leia `/home/box/tools/editor-video/referencias/reglas.md` inteiro.
2. Pergunte ou confirme: formato (9:16 ou 16:9; padrão é o da própria tomada), se quer legendas, e se há oferta para a placa final.
3. **Oferta (opcional):** se o Arthur passou produto, preço, CTA ou fotos, crie um `oferta.json` na pasta de trabalho:
   ```json
   {"produto": "Nome do produto", "preco": "9,90", "cta": "Quero o meu", "chamada": "", "fotos": ["produto.jpg"], "vocabulario": []}
   ```
   Preencha **só** com o que ele passou e apague os campos que não tiver. Fotos em `fotos/` ao lado do `oferta.json`. Sem oferta, o vídeo sai sem placa final (`cola` = 0).
4. Várias tomadas: uma por vídeo, salvo se ele pedir para juntar (`somar`). Se alguma parecer inutilizável, pergunte antes de deixá-la de fora.

## O caminho de cada vídeo

Trabalhe dentro de uma pasta de trabalho (ex.: `/home/box/tools/editor-video/teste` ou uma pasta do projeto). `novo` cria `Projetos/<data> - <título> (<código>)/` dentro da pasta onde você está.

**1. Criar.** `novo "<título>" <tomada> [--formato 9:16|16:9] [--girar 90] [--centro 0.5] [--oferta caminho/oferta.json]`
Converte a tomada, transcreve em português e mostra cada palavra com seu segundo. Se avisar que a tomada tem orientação diferente do formato, olhe `trabalho/fotograma.jpg` e repita com `--girar 90` se a pessoa saiu deitada. Com muito ruído de fundo: `python3 /home/box/tools/editor-video/scripts/limpar_voz.py <projeto> <tomada>` antes de cortar.

**2. Olhar a tomada.** Tire uma folha de quadros e **abra a imagem**:
`ffmpeg -i <projeto>/trabalho/<tomada>.mp4 -vf "fps=1,scale=270:-2,tile=6x3" -frames:v 1 <projeto>/trabalho/tomada-folha.jpg`
Anote onde está o rosto, onde a câmera se mexe e o que aparece. Daí sai onde vão os carteles.

**3. Cortar.** Escreva `trabalho/corte.json` (formato em `referencias/piezas.md`): trechos a manter, pausas longas e erros fora. Rode `bordes` e ajuste cada borda para cair num vale de energia; depois `cortar`, que compara palavra por palavra. Se marcar diferenças, resolva antes de seguir. A frase final vai completa.

**4. Pensar a ideia.** Cada criativo leva **uma ideia visual própria** tirada do que é dito (uma lista que se completa, antes/depois, um objeto desenhado, uma pergunta na tela). `/home/box/tools/editor-video/ejemplos/` mostra o nível de execução, mas são vídeos de **outro cliente** (sorteio de motos, em espanhol): servem para ver técnica, não para copiar conteúdo nem dados.

**5. Gráficos.** Escreva `graficos/build.py` com as peças de `referencias/piezas.md` (modelo em `estilo/build_modelo.py`). Use `W` e `H` para posicionar, assim o mesmo código serve para 9:16 e 16:9. Cada coisa entra no segundo em que é dita (segundos do corte, em `trabalho/trechos.txt` e `trabalho/palavras-corte.json`). Se houver oferta e `cola` > 0, termine com `placa_final(FIN, DUR)`. Revise com `quadros <projeto> 0.5,3.2,…` e **abra a imagem**: um quadro por cartel, já parado, e outro no meio das entradas.

**6. Legendas.** `legendas <projeto>`. Leia a lista que ele imprime: ortografia em português do Brasil e nada repetindo cartel. Corrija em `trabalho/correcciones.json`. Se o Arthur for legendar no CapCut, pule este passo e apague `graficos/subs.json` se existir.

**7. Final.** `render <projeto>`. Abra `trabalho/revision.jpg` e passe pela lista abaixo. Para mandar pelo chat: `leve "<arquivo FINAL>.mp4"`.

Qualquer mudança depois: mexa em `corte.json` ou `build.py` e repita a partir desse passo. Se o corte mudou, rode `cortar` e reencaixe os segundos dos gráficos e das legendas. Guarde cópia do `build.py` anterior antes de uma mudança grande.

## Lista antes de entregar
- [ ] `cortar` deu sem diferenças, ou você revisou cada uma.
- [ ] Nenhum cartel cortado pelas bordas nem com letras mordidas.
- [ ] Olhos e boca livres.
- [ ] Em 9:16, nada desenhado abaixo de y ≈ 1250 enquanto fala, salvo as legendas (ali ficam os botões do anúncio). Em 16:9, legendas na faixa de baixo, sem cobrir o rosto.
- [ ] Legenda e cartel nunca dizem a mesma coisa ao mesmo tempo nem se pisam.
- [ ] Placa final só com dados da oferta passados pelo Arthur; preço como "Apenas R$ X"; nenhum "Acessar agora".
- [ ] Português do Brasil com acentos em tudo que está escrito.
- [ ] Volume −14 LUFS e zero quadros pretos (o `render` informa).

Ao entregar, conte em poucas linhas o que fez, o que tirou da tomada e qual texto você escreveu que não foi dito nem passado pelo Arthur. Inclua os caminhos do vídeo final, da versão leve e do `trabalho/revision.jpg`.
