# THO.ads: landing page

Site estático (HTML + CSS + JS num arquivo só), publicado pelo GitHub Pages.

## Leads por e-mail
O formulário envia pelo **FormSubmit** para `contato.bubbleflow@gmail.com` (variável `LEAD_EMAIL` no fim do `index.html`).

**Na primeira vez:** faça um envio de teste pelo site. O FormSubmit manda um e-mail de **ativação** pra esse endereço. Clique em *Activate Form*. A partir daí, todo lead chega no e-mail com:
nome, e-mail, WhatsApp (com link wa.me), empresa, cidade, serviços de interesse, faixa de investimento, mensagem, UTMs da campanha, página e horário.
O lead também recebe uma resposta automática de confirmação.

Se o Meta Pixel ou o Google Analytics estiverem instalados no `<head>`, cada envio dispara `Lead` / `generate_lead`.

## Trocar fotos
Substitua os arquivos em `img/` usando **o mesmo nome**:

| arquivo | onde aparece | tamanho sugerido |
|---|---|---|
| hero.webp | primeira dobra | 1254×1254 |
| social-media.webp, trafego-pago.webp, reels-video.webp, landing-page.webp, crm.webp, automacao-ia.webp | cards de serviço | 1080×720 (3:2) |
| case-solar.webp | case | 1200×900 |
| equipe.jpg | sobre | 1500×600 |

## Prompts para gerar as fotos no ChatGPT
Estilo-base (cole no fim de cada prompt):
> fotografia realista, preto e branco com leve tom sépia quente, iluminação baixa e cinematográfica, fundo escuro desfocado, profundidade de campo rasa, sem texto, sem logotipos, proporção 3:2

1. **social-media.jpg**: mão segurando um smartphone mostrando um feed de Instagram em grade, mesa de escritório ao fundo
2. **trafego-pago.jpg**: notebook aberto mostrando um painel de anúncios com gráfico de linha subindo, vista em ângulo de 3/4
3. **reels-video.jpg**: câmera mirrorless num tripé gravando uma pessoa ao fundo com bastão de luz, visor da câmera aceso
4. **landing-page.jpg**: notebook numa mesa exibindo uma landing page moderna com título grande e botão
5. **crm.jpg**: monitor com um sistema CRM em modo escuro, lista de contatos e colunas de funil de vendas
6. **automacao-ia.jpg**: mão escrevendo um checklist num caderno espiral, itens marcados com check
7. **case-solar.jpg**: placas de energia solar num telhado, vista diagonal próxima, céu ao fundo (proporção 4:3)
8. **equipe.jpg**: equipe jovem de 4 pessoas em reunião ao redor de um notebook num escritório moderno, uma delas de costas com camiseta preta (proporção 5:2)
