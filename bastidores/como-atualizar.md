# Bastidores (para o Adrian)

| Pasta | O que é |
|---|---|
| `CLAUDE.md`, `guia/` | O roteiro que o Claude do Felipe segue |
| `COMECE-AQUI.html` | O guia visual; funciona sem internet |
| `mesa/index.html` | A página da Mesa, cópia de `kitchen/modelos/barbearia/mesa/` |
| `dados/` | O que se sabe do Studio Privé: briefing, marca e posts iniciais |
| `time/` | Cópia legível do papel de cada bot |
| `time-da-barbearia.zip` | O que se importa no OpenBot |

O molde mora na cozinha (`modelos/barbearia/`). Para refazer depois de mudar o molde ou os dados, na cozinha:

```bash
bastidores=../"Studio Prive"
cli/gerar-template-barbearia "$bastidores/time-da-barbearia.zip" --dados "$bastidores/dados"
cp modelos/barbearia/mesa/index.html "$bastidores/mesa/"
cp modelos/barbearia/time/*.md "$bastidores/time/"
```

Por que o Claude do Felipe cria a Mesa, e não o bot: dentro do OpenBot o Claude não tem a ferramenta de
artefatos. No aplicativo de computador, na aba Code, tem (plano Pro ou maior).

Só entra aqui informação pública do negócio. Nome e telefone de cliente, agenda e caixa ficam no computador do
Felipe.

O Felipe baixa pelo link do README. Para mandar o arquivo direto, gere (sem os bastidores):

```bash
git archive --format=zip --prefix=Time-Studio-Prive/ -o ~/Downloads/Time-Studio-Prive.zip main
```
