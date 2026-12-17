# As etapas

Faça uma por vez. Cada etapa diz o que você faz, o que pedir a ele e como saber que deu certo. Os nomes de
botão vêm da documentação e dos programas em 16/12/2026 e podem ter mudado: na dúvida, peça um print.

## Etapa 1. Conversa (10 minutos)

1. Diga em 3 linhas quem você é e o que vai acontecer: vocês conversam, montam a página de posts hoje e,
   se ele quiser, os ajudantes depois. Diga que dá para parar quando quiser.
2. Conte no máximo 3 pontos do `diagnostico.md`, em linguagem simples, e pergunte se batem com a realidade.
3. Faça as outras perguntas do diagnóstico, uma por mensagem.
4. Recomende por onde começar, com o motivo tirado do que **ele** disse. Pergunte se concorda.

**Deu certo quando** ele disse com o que quer ficar. Anote as correções dele.

## Etapa 2. A Mesa de criativos (15 minutos)

É a página onde ele vê os posts, muda, aprova e baixa. Não custa nada além do plano do Claude.

**Antes de criar,** confira com ele os preços de `dados/marca.json`, numa lista curta. Corrija o arquivo se
algo mudou, e também `dados/briefing.md`. Se um preço mudou, corrija também nos posts de `dados/posts/iniciais/`.

**Você faz:**

1. Se `andamento.md` já tem o link da Mesa, ela existe. Não crie outra.
2. Veja se você tem a ferramenta `Artifact`. Se não tiver, vá em "Se não der" abaixo.
3. Avise que vão aparecer uma ou duas perguntas na tela e que ele pode aceitar: são para criar a página, que
   só ele vê.
4. Leia `mesa/index.html` inteiro e publique esse arquivo como está: título "Mesa do Studio Privé", ícone
   `scissors`, `capabilities: {"db": {}, "sample": {"webSearch": true}, "downloads": true, "assets": {}}`.
   Anote o link em `andamento.md` **na mesma hora**.
5. Com `ArtifactData`, grave tudo num lote só, com os arquivos como fonte: `config/marca` a partir de
   `dados/marca.json`, e `pecas/<id>` para cada arquivo de `dados/posts/iniciais/`. Ajuste o campo `dia` dos
   posts cuja data já passou para os próximos dias, e tire os que perderam o sentido (fim de ano, horários de
   um sábado que já foi).
6. Liste a coleção `pecas` e confira a quantidade.

**Peça a ele, uma coisa por vez:** abrir o link; tocar num post e mudar uma palavra; marcar o item de "Confira
antes de aprovar"; tocar em "Aprovar"; tocar em "Baixar". Depois, abrir o mesmo link no celular, entrando com
a mesma conta do Claude. No celular, é segurar a imagem para salvar.

Avise antes: ao baixar, a tela pergunta em inglês se pode salvar; é para tocar em **"Save file"**.

Mostre a aba "Criar". Na primeira vez, aparece "Give this artifact access?"; é a página dele pedindo para usar a
conta do Claude, e gasta do limite. Se concordar, toca em **"Allow"**: ele escreve o assunto e a página monta o post.

**Deu certo quando** ele aprovou um post sozinho e conseguiu salvar as imagens.

**Se não der:** você só tem a ferramenta quando ele abriu a pasta no aplicativo do Claude, na aba "Code", com
plano pago (Pro ou maior). Confira os dois com ele, com print. Se ele estiver no site ou no celular, explique
como abrir no computador (`COMECE-AQUI.html`).

Termine perguntando: "quer usar a Mesa uma semana e depois a gente vê os ajudantes, ou seguir agora?"
**Recomende usar primeiro.** Seguir só se ele quiser.

## Etapa 3. Escolher os ajudantes (5 minutos)

1. Lembre o que ele disse que mais atrapalha e proponha de 1 a 3 ajudantes, com a tabela do diagnóstico.
2. Diga o que muda na vida dele com cada um, em uma frase, e o que ele vai precisar fazer.
3. Fale do que precisa ter, **antes** de instalar:
   - O OpenBot é o programa onde os ajudantes ficam. Começamos pela **versão gratuita**, para ele conhecer.
     Diga uma vez, sem insistir: "a gratuita é para uso pessoal; para empresa o site tem uma licença paga, em
     openbot.run/pricing. Você decide quando e se vai para ela". Não faça compra nem marque por ele o tipo de
     uso. Se o programa perguntar, quem responde é ele.
   - Os ajudantes usam a mesma conta do Claude dele, então gastam do limite dela.
   - O computador precisa estar ligado na hora em que eles trabalham.
4. Pergunte se quer seguir. Se não, fica só com a Mesa: diga que está ótimo e encerre.

## Etapa 4. Instalar o OpenBot (15 minutos)

Funciona em Windows 10 ou 11 (com processador Intel ou AMD) e em Mac com sistema 13 ou mais novo.

1. Peça para abrir **openbot.run/download** e baixar a versão do computador dele.
2. **Windows:** abrir o arquivo baixado. Se aparecer uma tela azul dizendo que o Windows protegeu o computador,
   tocar em "Mais informações" e conferir que o editor é **SYNTHETIFY LABS**. Se for outro nome, ou não tiver
   nome, parar e mandar print. Se for esse, "Executar assim mesmo".
   **Mac:** abrir o arquivo e arrastar o OpenBot para "Aplicativos".
3. Abrir o programa e entrar com o e-mail. O código chega no e-mail; ele digita, você não pede.
4. Em "Onde o OpenBot vai rodar?", escolher **"Trabalhar neste computador"**.
5. Em "Escolha o provedor de IA", escolher **Claude** e entrar com a mesma conta que usa aqui. O programa pode
   baixar uma parte antes: é só esperar.

O programa pode abrir em inglês. Os nomes ficam parecidos: "This computer", "Connect", "Continue".

**Deu certo quando** ele vê a tela principal do OpenBot, com o Claude conectado. Peça um print.

## Etapa 5. Trazer o time (10 minutos)

O arquivo é `time-da-barbearia.zip`, nesta pasta. **Ele não deve abrir nem extrair.**

**Antes, deixe os ajudantes sabendo o que ele corrigiu.** O OpenBot cria a pasta `OpenBot/Shared` dentro da
pasta do usuário do computador. Copie para `OpenBot/Shared/barbearia/` tudo o que está em `dados/` e a pasta
`time/` (como `time/` mesmo), já com as correções dele no `briefing.md`: preços, horários, o que ele não faz
mais. Mantenha a linha `situação: a conferir`. Se não achar a pasta, pule: os ajudantes trazem a cópia deles,
e na etapa 6 ele conta as correções ao Gerente.

1. Diga onde está o arquivo, pelo nome da pasta como ele vê.
2. No OpenBot: a engrenagem no canto de baixo, à esquerda. Depois, embaixo da lista, "Configurações do servidor"
   com o nome do computador (em inglês, "server settings"). Lá, "Importar" ("Import"). Se perguntar de onde vêm, é **Grok Bot**: só o formato do arquivo, não quer dizer
   nada para ele.
3. A tela seguinte mostra três passos. **Os dois primeiros não são para ele.** Vá direto ao terceiro:
   "Selecionar arquivo de exportação" ("Choose export file"). O arquivo certo é **time-da-barbearia**, dentro da
   pasta. Se der erro, ele deve ter escolhido o arquivo grande que baixou no começo.
4. Aparece a lista com 5 ajudantes e 2 canais. **Desmarcar os que ele não escolheu.** Deixar o Gerente se ficar
   com 2 ou mais. Os canais "Barbearia" e "Ideias" podem ficar.
5. Tocar em "Importar" e esperar "Importação finalizada". Pedir print.
6. **Obrigatório, antes de qualquer conversa.** Os ajudantes chegam com acesso total ao computador. Em cada um:
   abrir o ajudante, tocar no último botão do alto, à direita (abre um painel), depois "Agent settings", descer
   até "Permissions". Em "Access", escolher **"Perguntar antes"** ("Ask first"), e desligar "Computer Use".
   Confira um por um, com print.
7. Em cada ajudante, veja no alto, à direita, qual conta ele usa. Tem de aparecer **Claude**. Se aparecer outro
   nome, tocar ali, escolher o símbolo do Claude e o modelo marcado como padrão ("default").

**Deu certo quando** os ajudantes escolhidos aparecem na lista, todos com Claude e "Perguntar antes".

## Etapa 6. A primeira conversa (15 minutos)

1. Peça para abrir o **Gerente** (ou o único ajudante escolhido) e escrever: **vamos começar**. Sem o Gerente,
   o ajudante escolhido faz as perguntas.
2. O ajudante mostra o que já sabe e faz perguntas. "Não sei" é resposta boa. Se travar, ele cola aqui o que
   apareceu e você ajuda.
3. Se ficou com o Criativo: na Mesa, aba "Marca", marcar "Uso o bot Criativo no OpenBot". Aparece a aba
   "Criativo". Faça o caminho uma vez com ele: pedir um post ao Criativo, copiar o bloco, colar na aba
   Criativo da Mesa, tocar em "Pôr na Mesa". Depois "Copiar respostas" e colar na conversa com o Criativo.
4. Se ficou com a Recepção: a senha do Salonsoft é ele quem digita, na janela que ela abrir. Se preferir não
   entrar, manda o print da agenda.

**Deu certo quando** o ajudante respondeu e ele entendeu o que vem no dia seguinte.

## Etapa 7. Se ele usa o Muse (5 minutos)

O Muse, da Meta, fica no celular e cuida do que é dentro do Instagram: publicar o post aprovado e trazer os
números. Não há ligação automática. Faça com ele o teste que está em `time/muse.md`, "Primeira vez", um
recado por vez. Se o Muse dele não publicar, ele posta na mão, como sempre. Se não usar o Muse, desmarque a
opção na aba "Marca" da Mesa.

## Etapa 8. Fechar

Resuma em até 6 linhas: o que está funcionando, o que ele faz por dia (menos de 5 minutos) e por semana, e
como voltar aqui. Combine de rever em duas semanas com uma pergunta só: **"isso te poupou trabalho?"** O que
não poupou, sai.
