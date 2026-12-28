# 2. Escrever os capítulos

[Planejar](01-planejar.md) · [Guia](README.md) · Próximo: [Usar o template](03-template.md)

## O mapa

| Capítulo | Responde a |
|---|---|
| 1. Introdução | Por que esta pergunta? |
| 2. Fundamentação e Trabalhos Relacionados | O que precisamos saber? |
| 3. Proposta e Método | O que eu fiz? |
| 4. Resultados e Discussão | O que eu encontrei? |
| 5. Conclusão | Qual é a resposta? |

Esta é uma estrutura comum em engenharia, não uma regra. Você pode ter dois capítulos de método ou um capítulo por artigo, desde que o fio condutor continue lá.

## A ordem de escrita não é a ordem de leitura

**Método → Resultados → Fundamentação → Conclusão → Introdução → Resumo**

Comece pelo que você já sabe. Termine pelo que depende de todo o resto. Escreva a pergunta e os objetivos antes de tudo isso.

---

## Capítulo 1: Introdução

Inclua, nesta ordem:

1. Contexto e problema
2. Lacuna e pergunta de pesquisa
3. Objetivo geral
4. Objetivos específicos
5. Contribuições e suas publicações, se houver
6. Organização do texto

**Frases para começar**

- "Nos últimos anos, ... tornou-se importante porque ..."
- "No entanto, os métodos existentes ..."
- "Este trabalho propõe ..."
- "As principais contribuições são ..."
- "O restante deste trabalho está organizado da seguinte forma."

**Evite** suspense. Diga claramente o que você fez.

## Capítulo 2: Fundamentação e Trabalhos Relacionados

Este capítulo tem duas funções:

- **A fundamentação ensina.** Conceitos, modelos e notação que os *seus* próximos capítulos usam.
- **Os trabalhos relacionados posicionam.** O que os outros fizeram, o que falta e onde você entra.

Agrupe os artigos por **ideia**, e não um parágrafo por artigo.

| Lista de compras (evite) | Agrupado por ideia (faça assim) |
|---|---|
| "Silva fez A. Souza fez B. Santos fez C." | "Alguns métodos usam codificação [1], [2]. Eles são simples, mas reduzem a taxa de dados. Outros ..." |

Termine com uma tabela comparativa. A última linha é o seu trabalho.

**Corte:** se os próximos capítulos nunca usam um conceito, ele não pertence a este capítulo.

## Capítulo 3: Proposta e Método

1. **Modelo do sistema:** hipóteses, variáveis e notação
2. **Proposta:** primeiro um diagrama de blocos, depois os detalhes
3. **Configuração:** ferramentas com versões, parâmetros, bases de dados e sementes aleatórias
4. **Referências de comparação e métricas:** comparado com quem e medido como

Um artigo diz *o que* você escolheu. Uma dissertação também diz **por quê**. Por exemplo: "Testamos três valores, e este foi o mais estável."

**Teste:** outro aluno conseguiria repetir seu trabalho usando só este capítulo?

**Tempo verbal:** passado para o que você fez ("foram realizadas 1000 simulações"), presente para modelos e equações ("o sinal é dado por").

## Capítulo 4: Resultados e Discussão

Para **cada** figura ou tabela, escreva quatro movimentos:

1. **Apontar:** o que esta figura compara?
2. **Ler:** qual é o principal número ou tendência?
3. **Explicar:** por que isso acontece?
4. **Conectar:** a qual objetivo isso responde?

**Exemplo com números inventados:** "A Figura 4.2 compara o tempo de execução dos dois métodos. O método proposto leva 2 ms, e o de referência leva 9 ms. Isso ocorre porque a proposta evita a inversão de matriz. Este resultado cumpre o terceiro objetivo específico."

- Use palavras neutras: *mostrou, atingiu, indicou*. O número não precisa de "incrível".
- Se não tiver certeza da causa, diga: "Uma possível razão é ..."
- Resultados negativos contam. Se algo não funcionou, explique o que você aprendeu.

**Boas figuras:** eixos legíveis e com unidades, legenda que explica a figura e nada que possa ser removido.

## Capítulo 5: Conclusão

1. **Resposta:** volte à pergunta e a cada objetivo, um por um
2. **Limitações:** onde a resposta é válida e onde não é?
3. **Trabalhos futuros:** o que você faria com mais seis meses?

Não apresente resultados novos aqui.

**Teste do espelho:** leia só os Capítulos 1 e 5. Eles contam a mesma história?

## Resumo e Abstract

Escreva por último, em cinco passos: contexto, lacuna ou objetivo, método, resultados e conclusão. Conte o final e inclua o seu principal **número**.

As diretrizes do Inatel pedem um Resumo em português e um *Abstract* em inglês, cada um com palavras-chave. Escreva o Resumo em um único parágrafo, sem fórmulas nem abreviaturas.
