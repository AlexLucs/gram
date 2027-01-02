# context.md: GRAM / USDT, histórico diário (Binance Spot)

> Estado atual do projeto. Ler **antes** de qualquer revisão, correção ou melhoria.
> Atualizar ao final de cada conversa que altere o projeto.
> A única cópia válida é esta, na branch `main` do repositório. As regras de trabalho ficam no `CLAUDE.md`.

**Última atualização deste arquivo:** 02/01/2027
**Repositório:** `AlexLucs/gram` (branch `main`, público) · **Página:** https://alexlucs.github.io/gram/
**Situação:** em produção. Em 02/01/2027, todas as execuções do workflow desde 12/11/2026 tinham terminado com sucesso e o histórico ia até 01/01/2027 (876 candles, sem lacunas além da conhecida).

---

## 1. O que é

Gráfico interativo de candles diários do par **GRAM/USDT** (antigo TON) na Binance Spot, de **08/08/2024** até hoje. Tem duas formas de uso:

- **Online** (GitHub Pages): `index.html` + `dados/gram_1d.js`.
- **Offline**: `gram_offline.html`, um arquivo único com os dados embutidos que abre via `file://` sem internet.

Um workflow diário baixa os candles novos e faz o commit dos dados.

---

## 2. Estrutura do repositório

| Arquivo | Papel | Editado por |
|---|---|---|
| `index.html` | Página do gráfico (HTML+CSS+JS num só arquivo, canvas próprio, sem bibliotecas) | humano |
| `atualizar_gram.py` | Baixa os candles que faltam e gera os arquivos de dados | humano |
| `dados/gram_1d.csv` | **Fonte da verdade.** Formato kline da Binance, 12 colunas, timestamps em **ms UTC** | robô |
| `dados/gram_1d.js` | Gerado a partir do CSV (`window.GRAM_META`, `window.GRAM_DATA`) | robô |
| `gram_offline.html` | Gerado: `index.html` com o JS embutido | robô |
| `.github/workflows/atualizar.yml` | Atualização diária e regeneração da versão offline | humano |
| `.github/dependabot.yml` | PR mensal com versões novas das actions | humano |
| `.gitattributes` | `* text=auto eol=lf` | humano |
| `README.md` | Documentação de uso e configuração | humano |
| `CLAUDE.md` | Regras de trabalho do Claude neste repositório (lido no início de cada thread) | humano |
| `context.md` | Este arquivo | humano |

**Regra:** nunca entregar alterações manuais em `dados/*` ou `gram_offline.html`. O robô mantém esses arquivos, e uma cópia antiga apagaria dias já baixados. O PR leva **só os arquivos alterados**.

---

## 3. Dados: fontes e particularidades

- **Fonte principal:** `https://data.binance.vision/data/spot/daily/klines/GRAMUSDT/1d/GRAMUSDT-1d-AAAA-MM-DD.zip`, com `.CHECKSUM` (o SHA-256 é sempre verificado).
- **Reserva:** `https://data-api.binance.vision/api/v3/klines?symbol=GRAMUSDT&interval=1d&startTime=…&limit=1000`, usada quando o zip do dia ainda não foi publicado. Só aceita candles já fechados (`closeTime < agora`).
- **Não usar `api.binance.com`:** ele responde HTTP 451 para IPs dos EUA, onde rodam os runners do GitHub.
- **Rebranding TON → GRAM:** o histórico até **30/06/2026** é do par `TONUSDT`; desde **02/07/2026** é `GRAMUSDT` (conversão 1:1). **01/07/2026 não teve negociação** e está em `LACUNAS_CONHECIDAS` no script. O gráfico marca a data com a linha "TON → GRAM".
- **Timestamps:** desde 01/01/2025 a Binance publica os dados spot em **microssegundos** (16 dígitos). O script normaliza tudo para **ms** (`para_ms`). O CSV do repositório já está todo em ms.
- **Formato de `GRAM_DATA`:** `[openTime_ms, open, high, low, close, volume_GRAM, volume_USDT, negócios]`, um candle por linha, para diffs legíveis.
- `GRAM_META`: `{simbolo, primeiro, ultimo, candles}`. **Sem timestamp de geração**, de propósito: a saída é determinística.

---

## 4. `atualizar_gram.py`

- **Só usa a biblioteca padrão** (Python 3.9+; no GitHub roda com o 3.12 da imagem `ubuntu-24.04`).
- **Fluxo:**
  1. Lê o CSV (normaliza ms/µs; aceita linhas de 11 ou 12 colunas).
  2. Para cada dia, de último+1 até ontem (UTC), baixa o zip diário e confere o checksum. No primeiro 404, para.
  3. Completa o que faltar pela API.
  4. Valida: OpenTime à meia-noite UTC, OHLC coerente (`l ≤ min(o,c)`, `h ≥ max(o,c)`, valores > 0), avisa sobre lacunas desconhecidas.
  5. Regrava **só os arquivos cujo conteúdo mudou**, sempre com LF (também no Windows).
- **Opções:** `--offline` (gera também `gram_offline.html`), `--sem-rede` (só normaliza e regenera), `--forcar` (regrava tudo).
- **Erros** (`ErroDados`, `ConnectionError`): sai com código 1 **sem gravar nada**. O GitHub manda e-mail de falha, e a execução seguinte tenta de novo a partir do último dia salvo.
- **Testes:** as variáveis `GRAM_URL_DIARIO` e `GRAM_URL_API` apontam o script para um servidor local que imita a Binance.
- **Versão offline:** substitui a tag `<script src="dados/gram_1d.js" data-embutir></script>` por `<script>window.GRAM_EMBUTIDO=true; …dados…</script>` e escapa `</`. **Essa tag precisa existir no `index.html`.**

---

## 5. Workflow `.github/workflows/atualizar.yml`

- **Gatilhos:**
  - `cron: "20 1 * * *"` (01:20 UTC = 22:20 em Brasília);
  - `push` na `main` que altere `index.html` ou `atualizar_gram.py`, para regenerar a versão offline;
  - `workflow_dispatch`.
- **Atraso do agendamento:** o GitHub não cumpre o horário do cron. Entre 13/11/2026 e 02/01/2027 as execuções começaram quase sempre horas depois, em geral entre 06:30 e 10:00 UTC, e às vezes à tarde ou à noite. Dado de ontem ausente pela manhã não é, por si só, uma falha: a execução seguinte recupera os dias pendentes.
- **Execução:** `ubuntu-24.04`, `actions/checkout@v6` (Node 24), sem `setup-python`; `permissions: contents: write`; `concurrency` sem cancelamento.
- **Commit:** só se `git diff` acusar mudança. Mensagem `Dados GRAM até AAAA-MM-DD`, autor `github-actions[bot]`. Faz `git pull --rebase` antes do push e escreve o resultado no `$GITHUB_STEP_SUMMARY`.
- Commits feitos com o `GITHUB_TOKEN` não disparam o workflow de novo, então não há loop.
- **Configurações do repositório:** Workflow permissions = *Read and write*; Pages = branch `main`, pasta `/ (root)`. O robô faz push direto na `main`: uma proteção de branch que exija PR quebraria a atualização diária.

---

## 6. `index.html`: arquitetura e convenções

- Um só arquivo e nenhuma dependência externa. Canvas 2D desenhado à mão; tema escuro.
- **Painéis:** preço (~80%) e volume (~20%) no mesmo canvas, eixo de preço à **direita** (`M.r = 74`).
- **Funções:**
  - eixo vertical **auto-ajustado aos candles visíveis**, escala linear ou log, candles ou linha (com área);
  - médias móveis simples MM20/50/200;
  - períodos 1M · 3M · 6M · 1A · YTD · Tudo;
  - marcação TON → GRAM;
  - balão (tooltip) que acompanha o candle, crosshair "nos candles" ou "livre", fixar/liberar;
  - cartões "Candle selecionado" e "Resumo" (período visível, máxima e mínima históricas, distância da máxima).
- **Interação:**
  - roda do mouse ou pinça: zoom no ponto;
  - arrastar: desloca (sem Shift);
  - clique: fixa o crosshair; duplo clique: Tudo;
  - ←/→ (Shift = 10 candles), Home/End, +/−, Esc.
- **Celular (≤620px):** os cartões do candle selecionado somem (a linha de informação substitui) e o gráfico vem antes do Resumo.
- **Formatação:** tudo em pt-BR (`Intl.NumberFormat`). Preço com 3–4 casas (`US$ 1,210`); volumes abreviados (`mil`, `mi`, `bi`); datas em UTC.
- **Variação diária:** em relação ao **fechamento anterior** (no primeiro candle, à abertura).
- **Cores** (validadas com o validador de paleta do skill dataviz, contra a superfície `#151d29`):
  - alta `#20b486`, baixa `#e05b67`;
  - MM20 `#c98500`, MM50 `#3987e5`, MM200 `#d55181`;
  - destaque/rebranding `#e6c46a`;
  - linha de preço `#83aaff`.
  - Para mudar uma cor das médias, rodar o validador de novo.
- **Preferências** no `localStorage`, chave `gram-grafico-prefs` (`tipo`, `escala`, `ma`, `modo`, `periodo`), sempre dentro de try/catch.
- **Rodapé:** online mostra os links "Baixar versão offline · CSV · GitHub"; offline (`GRAM_EMBUTIDO`) mostra "Versão offline — dados até …".
- Se `GRAM_DATA` não carregar, a página mostra uma mensagem de erro em vez de quebrar.

---

## 7. Invariantes (não quebrar)

1. O CSV é a fonte da verdade, em ms UTC, um candle por dia, ordenado e sem duplicatas.
2. A saída do script é determinística (sem data de geração), para evitar commits vazios.
3. A tag `<script src="dados/gram_1d.js" data-embutir>` continua no `index.html`.
4. O script continua só com a biblioteca padrão.
5. Não usar `api.binance.com`.
6. A página continua funcionando via `file://`, sem `fetch` de dados locais.
7. `01/07/2026` continua em `LACUNAS_CONHECIDAS`.

---

## 8. Como testar

- **Script:** subir `python -m http.server` com zips falsos (timestamps em µs, `.CHECKSUM` correto ou propositalmente errado) e um `api.json`; rodar com `GRAM_URL_DIARIO`/`GRAM_URL_API` apontando para ele. Se houver proxy no ambiente, definir `NO_PROXY=127.0.0.1`. Conferir:
  - zip + API em sequência;
  - candle aberto ignorado;
  - segunda execução imprime "Sem novidades";
  - checksum errado sai com código 1 sem alterar o CSV.
- **Página:** Playwright com o Chrome em modo headless (na nuvem do Claude: `executable_path='/usr/bin/google-chrome'`, `args=['--no-sandbox']`); capturas em 1400×1050 e 390×844 (Tudo, 3M com hover, log+linha+MM200), sem erros no console.
- **Regeneração sem rede:** `python atualizar_gram.py --sem-rede --offline`. Na `main` sem alterações, deve imprimir "Sem novidades".
- **Depois dos testes:** `git restore dados gram_offline.html`, para não levar dados regravados ao PR.

---

## 9. Histórico de decisões

| Data | Decisão |
|---|---|
| 12/11/2026 | Migração do HTML offline único para o repositório `AlexLucs/gram`, com dados em `.js` separado e versão offline gerada |
| 12/11/2026 | Fonte `GRAMUSDT` (o TONUSDT parou em 30/06/2026); zip diário com SHA-256 e reserva em `data-api.binance.vision` |
| 12/11/2026 | Melhorias do gráfico: escala vertical automática, log, volume, MMs, períodos, marcação do rebranding, tooltip, pinça, preferências |
| 12/11/2026 | Workflow: `checkout@v6` (Node 24), sem `setup-python`, Dependabot mensal, gatilho por `push` para regenerar o offline, `pull --rebase` antes do push |
| 02/01/2027 | Preparação para o novo modelo de projetos do Claude: todo o conteúdo do projeto passa a ficar no repositório (instruções no `CLAUDE.md`, estado no `context.md`) e as entregas passam a ser por pull request |
| 02/01/2027 | `.gitattributes` incluído no repositório: constava neste documento, mas nunca tinha sido enviado |

---

## 10. Ideias / pendências

- [ ] PR nº 1 do Dependabot: `actions/checkout` da v6 para a v7. Aberto, à espera de revisão.
- [ ] Tabela dos candles visíveis, com cópia ou download em CSV só do período (oferecida, ainda não pedida).
