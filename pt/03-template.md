# 3. Usar o template em LaTeX

[Capítulos](02-capitulos.md) · [Guia](README.md) · Próximo: [Referências e boa escrita](04-referencias-e-escrita.md)

**[⬇ Baixar o template (.zip)](../template/Inatel-Dissertation-Template.zip?raw=true)**

O template está em inglês. Se for escrever em português, peça a versão original em português em bianca.s@inatel.br. Nela, a capa e alguns comandos descritos aqui são diferentes.

Segundo as notas originais do template, o uso dele é opcional. É sua responsabilidade conferir se o texto segue as diretrizes do programa, que estão na pasta `Diretrizes`. A capa e a folha de aprovação em inglês são uma tradução, não uma versão oficial. Por isso, confirme se elas são aceitas.

## 3.1 Primeiros passos

1. Baixe o `.zip`. Não descompacte.
2. No [Overleaf](https://www.overleaf.com), clique em **Novo projeto → Carregar projeto** (*New Project → Upload Project*) e escolha o `.zip`. O projeto é seu, e ninguém mais o vê até você compartilhar.
3. Se o PDF não aparecer, abra o menu ou as configurações do Overleaf e escolha `Dissertacao_Tese.tex` como documento principal.
4. Clique em **Recompilar**. O PDF aparece à direita.
5. Edite a capa e os seus dados, como explicado abaixo.
6. Recompile e confira as primeiras páginas.

## 3.2 Onde está cada coisa

| Quero mudar | Arquivo ou pasta |
|---|---|
| Capa | `Capa/CapaTex.tex` |
| Dados da folha de rosto | bloco **YOUR DATA** em `Dissertacao_Tese.tex` |
| Nomes da banca | `FolhaAprovacao/FolhaAprovacao.tex` |
| Epígrafe, dedicatória, agradecimentos | `Epigrafe`, `Dedicatoria`, `Agradecimentos` |
| Resumo e Abstract | `ResumoAbstract` |
| Capítulos | `Capitulos/Cap1.tex` a `Cap4.tex` |
| Siglas, símbolos e glossário | `AbrsSigsSymsGlos/AbrsSigsSymsGlos.tex` |
| Figuras | `Figuras` |
| Referências | `myreferences.bib` |
| Anexos e apêndices | `AnexosApendices` |
| Pacotes e configuração da página | `Preambulo/Configuracoes.tex` |

`Dissertacao_Tese.tex` é o arquivo principal. Ele chama todos os outros.

No template, `Cap1` é a introdução, `Cap2` e `Cap3` são o desenvolvimento, e `Cap4` é a conclusão.

## 3.3 Capa e folha de rosto

**Capa:** abra `Capa/CapaTex.tex`, encontre os quatro lugares marcados com `% <-- EDIT` e troque o texto antes da marca. A capa mostra exatamente o que você digita, então escreva o nome e o mês em maiúsculas.

**Folha de rosto:** preencha o bloco **YOUR DATA** em `Dissertacao_Tese.tex`.

> O título, o nome e o ano estão nos **dois** lugares. Se mudar em um, mude no outro.

Para doutorado, troque *Dissertation* por *Thesis* nos dois lugares, e mude o título acadêmico e o curso em **YOUR DATA**.

## 3.4 Adicionar um capítulo

1. Crie `Capitulos/Cap5.tex`.
2. Copie as primeiras linhas do `Cap2.tex` e mude o título e o label:

```latex
\chapter{Your Title}\setcounter{equation}{0}\label{ch:yourlabel}
	\HeadOuter{\thepage}
	\HeadInner{\chaptername\,\thechapter}
	\chead{\nouppercase\rightmark}
```

3. Em `Dissertacao_Tese.tex`, adicione `\include{Capitulos/Cap5}` na posição desejada. A ordem dessas linhas é a ordem dos capítulos.

## 3.5 Compilar só um capítulo

Em `Dissertacao_Tese.tex`, tire o `%` desta linha e escolha o capítulo:

```latex
\includeonly{Capitulos/Cap3}
```

Coloque o `%` de volta para gerar o documento completo.

## 3.6 Figuras, tabelas e equações

```latex
\begin{figure}[htbp]
	\centering
	\includegraphics[width = 0.8\linewidth]{Figuras/system-model.pdf}
	\caption[System model]{System model.}
	\label{fig:system-model}
\end{figure}

Figure~\ref{fig:system-model} shows ...
```

- O texto entre `[ ]` vai para a Lista de Figuras, sem ponto final. O texto entre `{ }` fica embaixo da figura.
- Nunca digite o número de uma figura à mão. Use `\ref`.
- Use prefixos nos labels: `fig:`, `tab:`, `eq:`, `sec:`, `ch:`.
- Prefira PDF para gráficos, porque eles não perdem qualidade.

## 3.7 Siglas

Defina cada sigla uma única vez em `AbrsSigsSymsGlos.tex`:

```latex
\DeclareAcronym{ofdm}{
	short = OFDM,
	long  = {orthogonal frequency division multiplexing},
	tag = Ac,
}
```

| Comando | Resultado |
|---|---|
| `\ac{ofdm}` | nome completo na primeira vez, sigla depois |
| `\acp{ofdm}` | plural |
| `\acs{ofdm}` | sempre a sigla, para títulos e legendas |
| `\acl{ofdm}` | sempre o nome completo |

A lista mostra **todas** as siglas do arquivo, mesmo as que você não usa. Apague os exemplos. Use `tag = Sy` para símbolos e `tag = Glos` para o glossário.

No Resumo, escreva as siglas à mão, porque os comandos usam o nome em inglês.

## 3.8 Referências

1. Copie a entrada BibTeX do IEEE Xplore ou do Google Scholar.
2. Cole em `myreferences.bib` e confira.
3. Cite com `\cite{chave}`.

O LaTeX numera e formata a lista para você.

## 3.9 Quando algo dá errado

| O que aparece | Causa provável |
|---|---|
| Mensagem de erro em vermelho | Erro de digitação ou falta de `}`. Corrija o **primeiro** erro e recompile. |
| `??` no PDF | O `\ref` aponta para um label que não existe |
| `[?]` no PDF | O `\cite` usa uma chave que não está no arquivo `.bib` |
| *Undefined control sequence* | Nome de comando errado ou pacote faltando |
| Um erro estranho depois de uma mudança grande | Limpe os arquivos em cache nos logs do Overleaf e recompile |
| Avisos sobre `\fancyhead` | Use `\HeadOuter` e `\HeadInner`, como na seção 3.4 |

Se você quebrar alguma coisa, abra o **Histórico** no Overleaf e volte.

## 3.10 Antes de entregar

- Apague todos os exemplos, inclusive as linhas com `\lipsum`, as figuras, as siglas e as referências
- Depois da defesa, substitua `FichaCat/FichaCat.pdf` pela ficha fornecida pela biblioteca
- Pergunte à secretaria se a versão final precisa da folha de aprovação assinada

## 3.11 O que dizem as diretrizes do Inatel

A pasta `Diretrizes` traz as diretrizes do curso de mestrado (2010). Estes são os pontos principais. **O documento é de 2010, então pergunte à secretaria quais regras ainda valem.**

| Tema | Diretriz |
|---|---|
| Papel e margens | A4. Esquerda 4 cm, direita 2,5 cm, superior 3,5 cm, inferior 2,5 cm |
| Texto | Times New Roman, 12 pt, espaçamento entre linhas de 1,5 |
| Legendas das figuras | Abaixo da figura, 10 pt, itálico |
| Títulos das tabelas | Acima da tabela |
| Numeração das páginas | Algarismos romanos minúsculos antes do texto e arábicos depois |
| Resumo | Um único parágrafo, sem fórmulas nem abreviaturas, com palavras-chave |
| Abstract | Tradução do Resumo para o inglês, com keywords |
| Dedicatória | Opcional |
| Conclusão | Deve corresponder aos objetivos |
| Anexos e apêndices | Anexos usam letras (A, B). Apêndices usam números (1 ou I) |
| Exemplares para a banca | Quatro |

**Pergunte sobre estes três pontos,** porque o template não segue o documento:

- **Citações:** as diretrizes recomendam autor e ano, em ordem alfabética. O template usa números, no estilo IEEE.
- **Programa:** as diretrizes mandam usar o Microsoft Word. O template usa LaTeX.
- **Idioma:** as diretrizes não dizem se o texto inteiro pode ser em inglês.
