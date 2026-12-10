---
title: "Defaults rather than choices"
date: "2026-12-10"
description: "Las skills acumulan reglas sin revisión ni pruebas. Estudios sobre AGENTS.md y skills muestran que no siempre mejoran el resultado, y cómo probar la tuya."
tags: ["agent skills", "AGENTS.md", "Claude Code", "costo de tokens", "UX writing", "salida estructurada"]
thumbnail: "/images/articles/defaults-rather-than-choices/cover.webp"
---

La skill de frontend de Anthropic lista el fondo crema, textos con serifa y un accent color terracota. Sobre el naranja (#D97757), está documentado que es el accent color de la propia interfaz de Claude, así que con un briefing básico, sin muchos detalles, es fácil ver que la página fue generada por IA, que toma el color de la propia marca de Anthropic.

El archivo llama a esos rasgos "defaults rather than choices", y un séptimo del texto de la skill es una gran lista de lo que hay que evitar. Las skills hechas por otras personas o empresas enseñan la forma de pensar de quien las escribió, y la mayoría de las personas empieza a crear skills pidiendo solo que agreguen reglas. Rara vez piden una revisión o piden a la propia IA que encuentre incoherencias y, sobre todo, nunca prueban. Al fin y al cabo, si funcionó una vez y trajo algún resultado, ¡está probado!

La IA, por defecto, solo agrega y no toca lo que ya fue definido, al fin y al cabo fueron meses pidiéndole que actuara así, entonces la skill se convierte en un depósito de pedidos, incluso repetidos, que entran completos en el contexto en cada activación. La IA puede reescribir, pero ese no es el comportamiento por defecto.

En el estudio de AGENTS.md, el acierto medio en 138 tareas fue de 60% sin el archivo, 58% con el archivo escrito por IA y 62% con el archivo escrito por desarrolladores. Solo la ventaja del humano sobre la IA es estadísticamente confiable, y los dos encarecen la tarea en cerca de 20%. En el WebDev-Skills-Bench (desarrollo web), la skill indicada bajó el acierto de Sonnet 4 en 4,2 puntos porcentuales, y una de otra tecnología, solo del mismo tamaño, en 3,3.

En skills de UX writing, investigación, persona o especificación, usar el conocimiento del propio equipo mejora la skill, porque la experiencia en tu producto pesa más que el promedio del mercado, y la voz y la marca de la empresa tienen que aparecer en los resultados.

Para saber si la skill entrega eso, ejecuta la misma tarea con y sin ella, más de una vez, en el modelo que usa tu equipo: un acierto aislado puede ser solo variación del modelo.

Anthropic recomienda una plantilla rígida para datos que lee otro sistema y un formato flexible para análisis. Con campos fijos, la prueba se vuelve revisar campos. La API impone el esquema JSON; la skill pide el formato en texto.

Antes de incluir nuevas reglas y pedidos, dile a la IA que revise la skill completa y la reescriba sin repeticiones. Tu skill nace de un error que viste a la IA cometer sin ella, y las skills de la comunidad muestran cómo otras personas resolvieron sus propios problemas.

---

Fuentes: [Anthropic, frontend-design SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) · [Anthropic, Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) · [Anthropic, Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) · [Evaluating AGENTS.md (arXiv)](https://arxiv.org/abs/2602.11988) · [WebDev-Skills-Bench (arXiv)](https://arxiv.org/abs/2608.23067)
