# 3. Use the LaTeX template

[Chapters](02-chapters.md) · [Guide](README.md) · Next: [References and good writing](04-references-and-writing.md)

The template is an Overleaf project. Ask for the link at bianca.s@inatel.br.

According to its original notes, using the template is optional. You are responsible for checking that your text follows the program's guidelines, which are in the folder `Diretrizes`. The English cover and approval page are a translation, not an official version, so confirm that they are accepted.

## 3.1 First steps

1. Open the link and make **your own copy** in Overleaf. Never write in the shared project.
2. Click **Recompile**. The PDF appears on the right.
3. Edit the cover and your data, as explained below.
4. Recompile and check the first pages.

## 3.2 Where everything is

| I want to change | File or folder |
|---|---|
| Cover | `Capa/CapaTex.tex` |
| Title page data | block **YOUR DATA** in `Dissertacao_Tese.tex` |
| Names of the committee | `FolhaAprovacao/FolhaAprovacao.tex` |
| Epigraph, dedication, acknowledgments | `Epigrafe`, `Dedicatoria`, `Agradecimentos` |
| Resumo and Abstract | `ResumoAbstract` |
| Chapters | `Capitulos/Cap1.tex` to `Cap4.tex` |
| Acronyms, symbols and glossary | `AbrsSigsSymsGlos/AbrsSigsSymsGlos.tex` |
| Figures | `Figuras` |
| References | `myreferences.bib` |
| Annexes and appendices | `AnexosApendices` |
| Packages and page settings | `Preambulo/Configuracoes.tex` |

`Dissertacao_Tese.tex` is the main file. It calls all the others.

In the template, `Cap1` is the introduction, `Cap2` and `Cap3` are the body, and `Cap4` is the conclusion.

## 3.3 Cover and title page

**Cover:** open `Capa/CapaTex.tex`, find the four places marked `% <-- EDIT` and change the text before the mark. The cover shows exactly what you type, so write your name and the month in capital letters.

**Title page:** fill in the block **YOUR DATA** in `Dissertacao_Tese.tex`.

> The title, name and year are in **both** places. If you change one, change the other.

For a doctorate, change *Dissertation* to *Thesis* in both places, and change the degree and the program in **YOUR DATA**.

## 3.4 Add a chapter

1. Create `Capitulos/Cap5.tex`.
2. Copy the first lines of `Cap2.tex` and change the title and the label:

```latex
\chapter{Your Title}\setcounter{equation}{0}\label{ch:yourlabel}
	\HeadOuter{\thepage}
	\HeadInner{\chaptername\,\thechapter}
	\chead{\nouppercase\rightmark}
```

3. In `Dissertacao_Tese.tex`, add `\include{Capitulos/Cap5}` in the position you want. The order of these lines is the order of the chapters.

## 3.5 Compile only one chapter

In `Dissertacao_Tese.tex`, remove the `%` from this line and choose the chapter:

```latex
\includeonly{Capitulos/Cap3}
```

Put the `%` back to build the full document.

## 3.6 Figures, tables and equations

```latex
\begin{figure}[htbp]
	\centering
	\includegraphics[width = 0.8\linewidth]{Figuras/system-model.pdf}
	\caption[System model]{System model.}
	\label{fig:system-model}
\end{figure}

Figure~\ref{fig:system-model} shows ...
```

- The text in `[ ]` goes to the List of Figures, without a final period. The text in `{ }` goes under the figure.
- Never type the number of a figure by hand. Use `\ref`.
- Use prefixes in the labels: `fig:`, `tab:`, `eq:`, `sec:`, `ch:`.
- Prefer PDF for plots, because they stay sharp.

## 3.7 Acronyms

Define each acronym once in `AbrsSigsSymsGlos.tex`:

```latex
\DeclareAcronym{ofdm}{
	short = OFDM,
	long  = {orthogonal frequency division multiplexing},
	tag = Ac,
}
```

| Command | Result |
|---|---|
| `\ac{ofdm}` | full name the first time, short form after that |
| `\acp{ofdm}` | plural |
| `\acs{ofdm}` | always short, for titles and captions |
| `\acl{ofdm}` | always long |

The list shows **all** the acronyms in the file, even if you do not use them. Delete the examples. Use `tag = Sy` for symbols and `tag = Glos` for the glossary.

In the *Resumo*, write the acronyms by hand, because the commands print them in English.

## 3.8 References

1. Copy the BibTeX entry from IEEE Xplore or Google Scholar.
2. Paste it into `myreferences.bib` and check it.
3. Cite it with `\cite{key}`.

LaTeX numbers and formats the list for you.

## 3.9 When something goes wrong

| You see | Probable cause |
|---|---|
| Red error message | A typo or a missing `}`. Fix the **first** error and recompile. |
| `??` in the PDF | `\ref` points to a label that does not exist |
| `[?]` in the PDF | `\cite` uses a key that is not in the `.bib` file |
| *Undefined control sequence* | Wrong command name or missing package |
| A strange error after a big change | Clear the cached files in the Overleaf logs and recompile |
| Warnings about `\fancyhead` | Use `\HeadOuter` and `\HeadInner`, as in section 3.4 |

If you break something, open **History** in Overleaf and go back.

## 3.10 Before you deliver

- Delete all example text, including the `\lipsum` lines, figures, acronyms and references
- After the defense, replace `FichaCat/FichaCat.pdf` with the card provided by the library
- Ask the program office whether the final version needs the signed approval page
