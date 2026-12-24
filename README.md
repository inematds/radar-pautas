# radar-pautas

[![radar-pautas — as 6 pautas de IA do dia](guia/assets/banner.jpg)](https://inematds.github.io/radar-pautas/guia/)

**🇧🇷 Português · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O radar-pautas é um script que lê, de uma vez, cerca de 20 sites de notícias de inteligência artificial (blogs das empresas, imprensa, Hacker News, Reddit e os projetos que mais ganharam estrelas no GitHub na semana) e devolve as 6 pautas mais quentes das últimas 24 horas. Serve para quem produz conteúdo e precisa decidir rápido o assunto do dia. Ele junta a mesma notícia vinda de vários sites, dá uma nota, confere se o link abre, avisa se você já fez algo parecido e, se pedir, sugere manchete, gancho e formato em português. Precisa de Python 3; o GitHub CLI (`gh`) e o Claude Code são opcionais.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/radar-pautas/guia/**

## Usar

```bash
git clone https://github.com/inematds/radar-pautas ~/projetos/radar-pautas
cd ~/projetos/radar-pautas
python3 radar.py --dry          # olhar as 6 pautas sem gravar
python3 radar.py --angulos      # gravar + manchete/gancho/formato em PT (Claude Code)
```

Abra `~/projetos/output/radar-pautas/<data>/radar.html` no navegador.

| Opção | Faz |
|---|---|
| `--horas 48` | janela de tempo (padrão 24) |
| `--n 8` | quantas pautas (padrão 6) |
| `--angulos` | manchete, por que importa, gancho, formato e palavra, pelo `claude -p` (assinatura) |
| `--sem-github` | sem os repositórios em alta |
| `--dry` | só imprime |

## Quanto custa

O guia e o kit são gratuitos, e o radar básico roda sem IA e sem chave de API. Só as sugestões de manchete e gancho, que são opcionais, pedem uma assinatura que inclua o Claude Code e gastam o limite do plano. Confira o preço no site oficial.

- **🧠 IA:** Só com a opção --angulos: o Claude Code sugere manchete, por que importa, gancho, formato e palavra. É um pedido por rodada, com todas as pautas juntas.
- **⚙️ Programa, sem IA:** O Python lê os sites, junta notícias repetidas, dá a nota, confere os links e grava a página com as pautas. Nada disso gasta IA.
- **🔌 Serviço externo:** Lê páginas públicas de notícias, sem chave. A busca no GitHub é opcional e usa sua conta pelo programa gh. O kit não usa API paga.

## O que vem no kit

Este kit serve para você decidir rápido o assunto do dia: ele reúne as notícias de inteligência artificial e mostra as pautas mais quentes, com o link da fonte. Para isso, você recebe:

**O que o radar faz**

- **[Leitor de notícias](radar.py)**: lê de uma vez 20 fontes públicas e separa o que saiu nas últimas 24 horas, ou no período que você escolher.
- **[Projetos em alta no GitHub](radar.py)**: busca projetos de IA criados nos últimos 7 dias que já têm 300 estrelas ou mais. Precisa do GitHub CLI.
- **[Agrupador com nota](radar.py)**: junta títulos parecidos num só assunto e dá nota por número de fontes, novidade e origem oficial.
- **[Conferência de links](radar.py)**: testa o link de cada pauta na hora e deixa de fora a que não tem nenhum link abrindo.
- **[Sugestão de ângulo](radar.py)**: sugere manchete, gancho (frase de abertura) e formato em português, se você pedir. Usa o Claude Code.
- **[Relatório do dia](radar.py)**: grava as pautas numa página para abrir no navegador, num texto e num arquivo de dados.
- **[Aviso de tema repetido](radar.py)**: avisa se a pauta lembra algo da sua lista de produções, quando ela existe no local que o programa espera.

**O que vem junto**

- **[Lista de fontes](fontes.json)**: guarda os sites lidos, o peso de cada um na nota e as palavras que filtram o que é IA. Dá para editar.
- **[Instruções para a sua IA](SKILL.md)**: ensina o Claude Code a rodar o radar, ler as notas e perguntar quais pautas você quer produzir.
- **[Agendamento diário](systemd)**: roda o radar todo dia às 7h30 em computador com Linux. Vem desligado; você liga se quiser.

## O processo, do início ao fim

🧠 sessão com o Nei · ⚙️ script/timer · 🤖 `claude -p` (assinatura)

| # | Passo | Comando / o que acontece | Quem |
|---|---|---|---|
| 1 | Coleta | `radar.py` lê os feeds de `fontes.json` em paralelo (e tenta de novo quando o site pede para esperar) + `gh search repos` | ⚙️ |
| 2 | Junta e dá nota | mesma notícia em vários sites vira um assunto; nota por fontes, recência, fonte oficial | ⚙️ |
| 3 | Confere | abre o link de cada pauta (só entra com 200) e procura parecido no `PRODUCOES-VIDEO.md` | ⚙️ |
| 4 | Ângulo | `--angulos`: manchete PT, gancho, formato (r7ex/explicavideo/carrossel) e palavra | 🤖 |
| 5 | Escolha | o Nei escolhe quais pautas viram vídeo ou carrossel | 🧠 |
| 6 | Diário (opcional) | `systemd/radar-pautas.timer` às 07:30 — **vem desligado**; ligar só com OK | ⚙️ |

## Fontes

`fontes.json`: OpenAI, Google AI, Google DeepMind, Hugging Face, NVIDIA, Mistral, GitHub Blog, The Verge, TechCrunch, Ars Technica, Wired, The Decoder, MarkTechPost, MIT News, Simon Willison, Hacker News (150+ pontos), r/LocalLLaMA, Tecmundo, Canaltech e Olhar Digital (esses três filtrados por palavras de IA). Testadas em 01/11/2026.

## Limites

- Feeds caem de vez em quando (um por rodada é normal); o resultado diz quais ficaram fora.
- O agrupamento é por palavras do título: às vezes junta de menos (duas manchetes muito diferentes do mesmo fato).
- O ângulo vê só título e resumo: número e fato, sempre da fonte aberta.

Licença: MIT.
