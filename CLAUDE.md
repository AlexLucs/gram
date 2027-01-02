# CLAUDE.md: GRAM / USDT

Gráfico histórico diário do GRAM/USDT (Binance Spot): GitHub Pages, versão offline e atualização diária via GitHub Actions. Responda sempre em **português do Brasil**.

## Antes de qualquer trabalho

- **Leia o `context.md`** (na raiz deste repositório) antes de qualquer revisão, correção, melhoria, análise de log ou dúvida sobre o código. Ele é a referência do estado atual: estrutura, fontes de dados, invariantes e decisões já tomadas.
- A versão válida do `context.md` é a da branch `main`. Se ele faltar, ou parecer desatualizado em relação ao código ou ao que o mantenedor disser, avise antes de seguir.
- Respeite os **invariantes** da seção 7 do `context.md`. Se a mudança pedida exigir quebrar algum, explique o impacto e peça confirmação antes.
- Para mudanças não triviais, mostre o plano de implementação e espere a aprovação do mantenedor antes de codificar.

## Durante o trabalho

- O robô faz commit na `main` todos os dias. Parta sempre da `main` atualizada.
- Trabalhe numa branch e abra um pull request. **Não faça merge nem push direto na `main`** sem o ok do mantenedor.
- O PR leva **só os arquivos que a tarefa exige**. **Nunca** inclua `dados/gram_1d.csv`, `dados/gram_1d.js` nem `gram_offline.html`: quem os mantém é o workflow, e uma cópia antiga apagaria dados já baixados. Os testes locais podem regravá-los; antes do commit, rode `git restore dados gram_offline.html`.
- Mantenha o padrão do projeto: script só com a biblioteca padrão do Python, página num único arquivo sem dependências externas, textos e formatação em pt-BR.
- O repositório é **público**: não grave nele senhas, tokens nem dados pessoais.

## Como testar

- Teste o que for possível antes de entregar: o script contra um servidor simulado e a página em headless, com capturas. O roteiro está na seção 8 do `context.md`.
- Diga claramente o que não pôde ser testado (por exemplo, acesso real à Binance).

## Ao terminar

- **Ofereça atualizar o `context.md`.** Liste em poucos tópicos o que mudaria: estado, decisões, novas pendências ou pendências concluídas.
- Se o mantenedor aceitar, atualize o arquivo no mesmo PR da mudança: corrija a data de "Última atualização" e acrescente uma linha ao "Histórico de decisões" para cada decisão relevante.
