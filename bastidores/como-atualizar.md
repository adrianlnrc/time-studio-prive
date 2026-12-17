# Bastidores (para quem mantém)

Este repositório é a única fonte do time do Studio Privé. Não depende de nenhum outro.

| Pasta | O que é |
|---|---|
| `CLAUDE.md`, `guia/` | O roteiro que o Claude do Felipe segue |
| `COMECE-AQUI.html` | O guia visual; funciona sem internet |
| `mesa/index.html` | A página da Mesa de criativos |
| `dados/` | O que se sabe do Studio Privé: briefing, marca e posts iniciais |
| `time/` | As regras e o papel de cada bot |
| `bastidores/` | `template.json` (bots, canais e rotinas), `skills/`, `avatares/` e o gerador |
| `time-da-barbearia.zip` | O que se importa no OpenBot, gerado a partir do que está acima |

Mudou `time/`, `dados/` ou `bastidores/`? Refaça o pacote:

```bash
python3 bastidores/gerar-pacote.py
```

O Felipe baixa pelo link do README. Para mandar o arquivo direto, gere (sem os bastidores):

```bash
git archive --format=zip --prefix=Time-Studio-Prive/ -o ~/Downloads/Time-Studio-Prive.zip main
```

- **Quem cria a Mesa é o Claude do Felipe**, no aplicativo de computador, aba Code, com plano Pro ou maior.
  Dentro do OpenBot o Claude não tem a ferramenta de artefatos, por isso o bot e a Mesa trocam posts por
  copiar e colar.
- **O OpenBot mostra a descrição do bot inteira** na primeira tela, e importa os bots com acesso total. O guia
  trata dos dois.
- Só entra aqui informação pública do negócio. Nome e telefone de cliente, agenda e caixa ficam no computador
  do Felipe.
