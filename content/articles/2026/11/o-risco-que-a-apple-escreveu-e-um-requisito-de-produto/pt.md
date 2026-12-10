---
title: "O risco que a Apple escreveu é um requisito de produto"
date: "2026-11-12"
description: "No relatório anual, a Apple avisa que agentes de IA podem agir de forma imprevisível e irreversível. Para quem desenha produto, são requisitos de design em linguagem jurídica."
tags: ["agentes de IA", "Apple", "heurísticas de Nielsen", "reversibilidade", "critério de aceite"]
thumbnail: "/images/articles/o-risco-que-a-apple-escreveu-e-um-requisito-de-produto/cover.webp"
---

A Apple escreveu em seu relatório anual (o 10-K), divulgado em 3 de novembro, que agentes de IA podem agir de formas não intencionais ou imprevisíveis. O fator de risco de IA fala em dano de reputação, competitivo e financeiro. Quem desenha produto encontra ali também requisitos de design em linguagem jurídica.

O parágrafo descreve agentes que acessam sistemas, alteram código, enviam comunicações e concluem transações. Sobre as consequências, o texto aponta que apagar dados ou concluir transações pode ser difícil ou impossível de reverter. Sobre o teste, afirma que muitas dessas tecnologias não são determinísticas, que o comportamento delas pode ser difícil de antecipar, controlar, testar e auditar e que os erros podem se acumular em fluxos de várias etapas.

Podemos ler a irreversibilidade como critério de autonomia. A heurística 3 de Nielsen (controle e liberdade do usuário) pede uma saída de emergência para deixar a ação indesejada sem passar por um processo longo. Na tela, a saída de emergência vem depois de um clique do próprio usuário. Com agente, vem depois de uma ação que o usuário talvez nem tenha visto, então ela tem que existir antes. A heurística 5 (prevenção de erros) dá uma das formas desse "antes": uma opção de confirmação apresentada ao usuário antes de ele se comprometer com a ação.

Em um fluxo de várias etapas, o erro pequeno da etapa dois vira a premissa da etapa três, e o agente segue em frente a partir dele. Se só o resultado final é conferido, ninguém sabe onde o erro começou. E quando a tecnologia não é determinística, repetir o mesmo pedido pode produzir outro caminho, o que deixa o teste do resultado final ainda menos informativo.

Dá para transformar essas leituras em passos:
1. Listar cada ação que o agente pode executar e marcar se tem volta.
2. Pedir confirmação do usuário nas ações sem volta (apagar, pagar e, conforme o produto, enviar) e deixar as reversíveis rodarem com aviso e botão de desfazer.
3. Registrar cada etapa do fluxo, com o que o agente leu e o que decidiu.
4. Escrever o critério de aceite para cada etapa, além do resultado final.

Daí sai uma regra de design: quanto mais difícil de testar é uma ação, mais cedo o usuário precisa poder pará-la. Confirmação antes, quando não tem volta; desfazer depois, quando tem.

---

Fontes: [CNBC](https://www.cnbc.com/2026/11/03/apple-warns-of-ai-agents-behave-in-unintended-or-unpredictable-ways.html) · [SEC (Apple 10-K FY2026)](https://www.sec.gov/Archives/edgar/data/0000320193/000032019326000026/aapl-20260926.htm) · [Nielsen Norman Group](https://www.nngroup.com/articles/ten-usability-heuristics/)
