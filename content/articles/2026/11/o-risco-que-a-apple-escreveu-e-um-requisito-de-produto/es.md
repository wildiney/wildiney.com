---
title: "El riesgo que Apple escribió es un requisito de producto"
date: "2026-11-12"
description: "En su informe anual, Apple advierte que los agentes de IA pueden actuar de forma imprevisible e irreversible. Para quien diseña producto, son requisitos de diseño en lenguaje jurídico."
tags: ["agentes de IA", "Apple", "heurísticas de Nielsen", "reversibilidad", "criterios de aceptación"]
thumbnail: "/images/articles/o-risco-que-a-apple-escreveu-e-um-requisito-de-produto/cover.webp"
---

Apple escribió en su informe anual (el 10-K), divulgado el 3 de noviembre, que los agentes de IA pueden actuar de formas no intencionadas o imprevisibles. El factor de riesgo de IA habla de daño reputacional, competitivo y financiero. Quien diseña producto encuentra allí también requisitos de diseño en lenguaje jurídico.

El párrafo describe agentes que acceden a sistemas, modifican código, envían comunicaciones y completan transacciones. Sobre las consecuencias, el texto señala que borrar datos o completar transacciones puede ser difícil o imposible de revertir. Sobre las pruebas, afirma que muchas de estas tecnologías no son deterministas, que su comportamiento puede ser difícil de anticipar, controlar, probar y auditar, y que los errores pueden acumularse en flujos de varios pasos.

Podemos leer la irreversibilidad como criterio de autonomía. La heurística 3 de Nielsen (control y libertad del usuario) pide una salida de emergencia para abandonar la acción no deseada sin pasar por un proceso largo. En la pantalla, la salida de emergencia viene después de un clic del propio usuario. Con un agente, viene después de una acción que el usuario quizá ni haya visto, así que tiene que existir antes. La heurística 5 (prevención de errores) da una de las formas de ese "antes": una opción de confirmación presentada al usuario antes de que se comprometa con la acción.

En un flujo de varios pasos, el pequeño error del paso dos se convierte en la premisa del paso tres, y el agente sigue adelante a partir de él. Si solo se revisa el resultado final, nadie sabe dónde empezó el error. Y cuando la tecnología no es determinista, repetir la misma petición puede producir otro camino, lo que vuelve la prueba del resultado final todavía menos informativa.

Estas lecturas se pueden convertir en pasos:
1. Listar cada acción que el agente puede ejecutar y marcar si tiene vuelta atrás.
2. Pedir confirmación del usuario en las acciones sin vuelta atrás (borrar, pagar y, según el producto, enviar) y dejar que las reversibles se ejecuten con aviso y botón de deshacer.
3. Registrar cada paso del flujo, con lo que el agente leyó y lo que decidió.
4. Escribir el criterio de aceptación de cada paso, además del resultado final.

De ahí sale una regla de diseño: cuanto más difícil de probar es una acción, antes necesita el usuario poder detenerla. Confirmación antes, cuando no hay vuelta atrás; deshacer después, cuando la hay.

---

Fuentes: [CNBC](https://www.cnbc.com/2026/11/03/apple-warns-of-ai-agents-behave-in-unintended-or-unpredictable-ways.html) · [SEC (Apple 10-K FY2026)](https://www.sec.gov/Archives/edgar/data/0000320193/000032019326000026/aapl-20260926.htm) · [Nielsen Norman Group](https://www.nngroup.com/articles/ten-usability-heuristics/)
