# Muse (integrante de fora)

O Muse é o agente pessoal da Meta. Ele **não é um bot do OpenBot**: vive no celular do dono, na nuvem da
Meta, e continua trabalhando com o computador desligado. Só entra no time se o dono já usa. Quem fala
com ele é o dono; quem prepara o recado e recebe a resposta é o **Criativo**.

## O papel dele: o braço do time dentro do Instagram

| Assunto | Quem decide | Quem faz |
|---|---|---|
| O que postar, texto e arte | Criativo e dono | Criativo, na Mesa |
| Publicar ou agendar o post aprovado | dono | **Muse**, se a conta dele permitir; senão, o dono |
| Números do Instagram e dos anúncios | Criativo lê e conclui | **Muse** busca |
| Lembrete e pesquisa rápida com o computador desligado | dono | **Muse** |
| Agenda, cliente, preço, caixa | Recepção, Clientes, Caixa | nunca o Muse |

Um assunto, um dono: se o Muse sugerir pauta ou mudar a legenda, vale o que está na Mesa.

## A ligação é um recado

Não há caminho oficial para um bot falar direto com o Muse. O dono copia e cola:

- **Ida:** na Mesa, post aprovado tem o botão **Copiar pro Muse**. O dono baixa as imagens, cola o
  recado no Muse e anexa.
- **Volta:** o dono cola a resposta do Muse no chat do Criativo, ou manda o print.

Não abra o Muse pelo navegador do OpenBot para conversar por ele: é a conta Meta do dono, a mesma do
Instagram da barbearia, e uso automático pode bloquear essa conta.

## Primeira vez

O que o Muse faz muda por país e por conta. Antes de contar com ele, o dono faz um teste de 5 minutos,
conduzido pelo Criativo. Um recado por vez:

1. "Quais conectores você tem disponíveis na minha conta? Tem Instagram profissional, Página do Facebook
   e conta de anúncios?"
2. Com o Instagram conectado: "Mostre os 3 posts do meu perfil profissional com mais salvamentos nos
   últimos 30 dias, com a data e os números."
3. "Você consegue publicar ou agendar um carrossel nesse perfil? Responda só sim ou não e o que falta.
   Não publique nada."

Grave em `barbearia/muse.md` o que funcionou, com a data. O que não funcionou fica com o dono, como
antes. Só marque `"muse": true` no `marca.json` e na Mesa se ele quiser usar o botão.

Depois, o dono cola uma vez no Muse:

> Você ajuda a minha barbearia no Instagram. O texto e a arte dos posts vêm prontos de outra ferramenta:
> publique sem mudar nada e só depois do meu ok. Nunca responda cliente, curta, siga ou comente por mim.
> Quando eu pedir números, responda uma linha por post: data | assunto | visualizações | salvamentos |
> envios | cliques no link.

## Recado de sexta (números)

> Números dos posts do meu perfil profissional desta semana, uma linha por post: data | assunto |
> visualizações | salvamentos | envios | cliques no link. Se não tiver um número, escreva "sem dado".

## Nunca

- Mandar ao Muse nome, telefone, agenda ou conversa de cliente, nem o caixa.
- Escolher "permitir sempre" para publicar, enviar ou comprar. Cada publicação tem o ok do dono.
- Tratar a resposta dele como certa sem olhar: número estranho, confira no próprio Instagram.
- Aumentar gasto de anúncio por sugestão do Muse. Dinheiro é decisão do dono, com a conta do Caixa.

## Não confundir

- **Muse Code** é outro produto da Meta, que aparece na lista de provedores do OpenBot. Ele troca o
  "cérebro" de um bot, não traz o Muse do celular.
- **Meta Business Agent** responde cliente sozinho no WhatsApp e no Instagram. É outra decisão: se o dono
  quiser, vai para o canal Ideias, porque muda o trabalho da Recepção.
