<img src="assets/banner_en.svg" width="100%" alt="noisap noc, read backwards: con pasión (with passion). Data modelling, R, and old texts in cipher">

**English** · [Español](README.es.md)

I'm Carlos Ortega, a data scientist and independent consultant in Spain. I have coordinated the [Madrid R Users Group](https://madrid.r-es.org) since 2012, I have written a book on modelling data and several R packages, and I study old texts in cipher.

## The book

<a href="https://coforfe.github.io/the-art-of-modelling-data/"><img src="assets/cover_en.jpg" align="left" width="190" hspace="20" alt="Cover of The Art of Modelling Data"></a>

### [The Art of Modelling Data](https://coforfe.github.io/the-art-of-modelling-data/)

Data modelling with R and Python, from exploration and cleaning to validation, interpretation and deployment. It also covers how to approach these techniques in a business, and which messages to convey.

25 chapters with commented code, 180 figures and 179 tables.

**[Read the free sample](https://leanpub.com/theartofmodellingdata/sample.pdf)** · [Get it on Leanpub](https://leanpub.com/theartofmodellingdata) · [Spanish edition](https://coforfe.github.io/the-art-of-modelling-data/es/)

<br clear="left">

## R packages

### [h2oplyr](https://github.com/coforfe/h2oplyr)

Tidy data manipulation on remote H2O frames: select, filter, mutate, aggregate, join and reshape, with all the work done in the H2O cluster. On CRAN, with a tutorial.

```r
install.packages("h2oplyr")
```

[Code and guide on GitHub](https://github.com/coforfe/h2oplyr) · [CRAN](https://cran.r-project.org/package=h2oplyr)

### [shapiqR](https://github.com/coforfe/shapiqR)

Which features moved a prediction, and which ones moved it together? Shapley values and interactions of any order, exact for tree models. An R port of the Python library [shapiq](https://github.com/mmschlk/shapiq), with C++ kernels.

```r
remotes::install_github("coforfe/shapiqR")
```

### [emeansRcpp](https://github.com/coforfe/emeansRcpp)

k-means for large data, in a few passes. An R port, with a C++ engine, of e-means, the mini-batch algorithm published by Meta FAIR in 2026. The result is a `kmeans` object, so code written for `kmeans()` keeps working.

```r
remotes::install_github("coforfe/emeansRcpp")
```

## Elections

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://coforfe.github.io/elecciones-generales-2026/"><img src="assets/elections.jpg" alt="Polls from 2024 to 2026, the trend of the poll aggregator and the result of 29 November 2026 for PP, PSOE, VOX and SUMAR"></a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/coforfe/elecciones-generales-2026">Spain's 2026 general election</a></h3>
<p>Eleven ways to estimate the same election in R: MRP, raking, calibration, a Bayesian poll aggregator and seats by province. Each one is then checked against the result of 29 November, including the ones that failed.</p>
<p><b><a href="https://coforfe.github.io/elecciones-generales-2026/">Read the summary</a></b> (in Spanish) · <a href="https://github.com/coforfe/elecciones-generales-2026">Approaches, results and code</a></p>
</td>
</tr>
</table>

<sub>Made with Claude models. Estimated before the election and published afterwards; the results are taken from Wikipedia.</sub>

## Texts in cipher

Each study is reproducible: the code, data and sources are in its repository, along with what remains in doubt.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/cartas-cifradas"><img src="assets/letters.jpg" alt="Lines from letters in cipher of the 16th and 17th centuries"></a>
<h3><a href="https://github.com/coforfe/cartas-cifradas">Letters in cipher, 1521-1841</a></h3>
<p>Secret correspondence from Spanish history: why each letter was written, who is who, and how the key was rebuilt. <b>Start here</b>: it links to every letter.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/anuncios-en-clave"><img src="assets/notices.jpg" alt="Classified notice partly in cipher, El Liberal, 1908"></a>
<h3><a href="https://github.com/coforfe/anuncios-en-clave">Notices in cipher in the press</a></h3>
<p>70 disguised messages, most of them between lovers, printed in Spanish newspapers from 1907 to 1913.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/voynich-decipherment-tests"><img src="assets/voynich.jpg" alt="Folio 103r of the Voynich manuscript, with the words of one line boxed"></a>
<h3><a href="https://github.com/coforfe/voynich-decipherment-tests">The Voynich manuscript</a></h3>
<p>143 tests of what the text is and is not. It has structure, but not that of any language tried. Not deciphered.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/libro-mudo-sacromonte"><img src="assets/mute-book.jpg" alt="Engraved lead sheet with lines of unknown signs"></a>
<h3><a href="https://github.com/coforfe/libro-mudo-sacromonte">The Mute Book of the Sacromonte</a></h3>
<p>A lead book found in Granada in the late 16th century, in signs nobody can read. Transcribed and tested. Not deciphered.</p>
</td>
</tr>
</table>

<sub>The transcriptions and readings were made with Claude models and have yet to be reviewed by an expert.</sub>

## History

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://coforfe.github.io/castillo-olite-1939/"><img src="assets/castillo-olite.jpg" alt="1945 map of Cartagena harbour with the course of the Castillo Olite in front of La Parajola battery"></a>
</td>
<td width="50%" valign="top">
<h3><a href="https://coforfe.github.io/castillo-olite-1939/">The sinking of the Castillo Olite</a></h3>
<p>Cartagena, 7 March 1939: a coastal gun sinks a ship with some two thousand of Franco's soldiers on board. An animated reconstruction on a 1945 map, with what happened before and after in the city. Every scene cites its sources, and a voice now reads the commentary aloud.</p>
<p><b><a href="https://coforfe.github.io/castillo-olite-1939/">Watch and listen</a></b> (10 minutes, in Spanish) · <a href="https://github.com/coforfe/castillo-olite-1939">Sources and code</a></p>
</td>
</tr>
</table>

<sub>Made with Claude models and yet to be reviewed by a historian.</sub>

## R and the community

- **[Madrid R Users Group](https://github.com/coforfe/Grupo_R_Madrid)**: materials from our meetings since 2021. [Join us on Meetup](https://www.meetup.com/grupo-de-usuarios-de-r-de-madrid/).
- **[Tidymodels workshop](https://github.com/coforfe/99_R_Barcelona_tidymodels)** and **[talk](https://github.com/coforfe/99_R_Barcelona_2023)** from the 2023 R conference in Barcelona.
- **[Explaining a tidymodels model](https://github.com/coforfe/99_tidymodels_explain_diabetes)**, with diabetes data.

## Contact

[LinkedIn](https://es.linkedin.com/in/carlosortegafernandez) · [Questions about the book](https://github.com/coforfe/the-art-of-modelling-data/issues)

<sub>Images: letters and notice, Biblioteca Nacional de España, CC BY 4.0, cropped. Voynich, Beinecke MS 408, Yale University Library, cropped and marked. Mute Book, G. A. Wiegers and P. S. van Koningsveld (Brill, 2023), <a href="https://doi.org/10.6084/m9.figshare.24138933.v1">figshare</a>, CC BY 4.0, cropped, contrast adjusted. Map of Cartagena, MTN50, first edition, 1945, CC BY 4.0 ign.es, with the reconstruction drawn on it.</sub>
