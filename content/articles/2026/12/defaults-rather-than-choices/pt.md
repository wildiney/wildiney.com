---
title: "Defaults rather than choices"
date: "2026-12-10"
description: "Skills acumulam regras sem revisão nem teste. Estudos sobre AGENTS.md e skills mostram que nem sempre melhoram o resultado, e como testar a sua."
tags: ["agent skills", "AGENTS.md", "Claude Code", "custo de tokens", "UX writing", "saída estruturada"]
thumbnail: "/images/articles/defaults-rather-than-choices/cover.webp"
---

A skill de frontend da Anthropic lista o background creme, textos com serifa e accent color terracota. Sobre o laranja (#D97757), está documentado que é a accent color da própria interface do Claude, então em um briefing básico, sem muitos detalhes, fica fácil de ver que a página foi gerada por IA, que puxa a cor da própria marca da Anthropic.

O arquivo chama esses traços de "defaults rather than choices", e um sétimo do texto da skill é uma grande lista do que evitar. Skills feitas por outras pessoas/empresas ensinam o modo de pensar de quem escreveu, e a maioria das pessoas começa a criar skills pedindo apenas para acrescentar regras. Raramente pedem revisão ou pedem para a própria IA achar incoerências e, principalmente, nunca testam. Afinal, se funcionou uma vez e trouxe algum resultado, está testado!

A IA, por padrão, só acrescenta e não mexe no que já foi definido, afinal foram meses pedindo para que ela agisse dessa forma, então a skill vira um depósito de pedidos, inclusive repetidos, que entram inteiros no contexto a cada ativação. A IA pode reescrever, mas isso não é o comportamento padrão.

No estudo do AGENTS.md, o acerto médio em 138 tarefas foi de 60% sem o arquivo, 58% com o arquivo escrito por IA e 62% com o arquivo escrito por desenvolvedores. Só a vantagem do humano sobre a IA é estatisticamente confiável, e os dois encarecem a tarefa em cerca de 20%. No WebDev-Skills-Bench (desenvolvimento web), a skill indicada derrubou o acerto do Sonnet 4 em 4,2 pontos percentuais, e uma de outra tecnologia, só do mesmo tamanho, em 3,3.

Em skills de UX writing, pesquisa, persona ou especificação, usar o conhecimento do próprio time melhora a skill, pois a expertise no seu produto pesa mais que a média do mercado, e a voz e a marca da empresa têm de aparecer nos resultados.

Para saber se a skill entrega isso, rode a mesma tarefa com e sem ela, mais de uma vez, no modelo que o time usa: um acerto isolado pode ser só variação do modelo.

A Anthropic recomenda template rígido para dado que outro sistema lê e formato flexível para análise. Com campos fixos, o teste vira conferir campos. A API impõe o esquema JSON; a skill pede o formato em texto.

Antes de incluir novas regras e pedidos, diga à IA para revisar a skill inteira e reescrever sem repetições. Sua skill nasce de um erro que você viu a IA cometer sem ela, e as skills da comunidade mostram como outras pessoas resolveram seus próprios problemas.

---

Fontes: [Anthropic, frontend-design SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) · [Anthropic, Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) · [Anthropic, Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) · [Evaluating AGENTS.md (arXiv)](https://arxiv.org/abs/2602.11988) · [WebDev-Skills-Bench (arXiv)](https://arxiv.org/abs/2608.23067)
