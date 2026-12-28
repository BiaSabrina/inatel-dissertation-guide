# 3. Usar o template em LaTeX

[Capítulos](02-capitulos.md) · [Guia](README.md) · Próximo: [Referências e boa escrita](04-referencias-e-escrita.md)

O template é um projeto do Overleaf, em inglês. Peça o link em bianca.s@inatel.br. Se for escrever em português, peça a versão original em português. Nela, a capa e alguns comandos descritos aqui são diferentes.

Segundo as notas originais do template, o uso dele é opcional. É sua responsabilidade conferir se o texto segue as diretrizes do programa, que estão na pasta `Diretrizes`. A capa e a folha de aprovação em inglês são uma tradução, não uma versão oficial. Por isso, confirme se elas são aceitas.

## 3.1 Primeiros passos

1. Abra o link e faça **a sua própria cópia** no Overleaf. Nunca escreva no projeto compartilhado.
2. Clique em **Recompilar**. O PDF aparece à direita.
3. Edite a capa e os seus dados, como explicado abaixo.
4. Recompile e confira as primeiras páginas.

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
