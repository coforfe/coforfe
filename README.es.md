<img src="assets/banner_es.svg" width="100%" alt="noisap noc, leído del revés: con pasión. Modelado de datos, R y textos antiguos en clave">

[English](README.md) · **Español**

Soy Carlos Ortega, científico de datos y consultor independiente en España. Coordino el [Grupo de Usuarios de R de Madrid](https://madrid.r-es.org) desde 2012, he escrito un libro sobre modelado de datos y varios paquetes de R, y estudio textos antiguos en clave.

## El libro

<a href="https://coforfe.github.io/the-art-of-modelling-data/es/"><img src="assets/cover_es.jpg" align="left" width="190" hspace="20" alt="Portada de El arte de modelar datos"></a>

### [El arte de modelar datos](https://coforfe.github.io/the-art-of-modelling-data/es/)

El modelado de datos con R y Python, desde la exploración y la limpieza hasta la validación, la interpretación y la puesta en producción. También explica cómo enfocar estas técnicas en la empresa y qué mensajes transmitir.

25 capítulos con código comentado, 180 figuras y 179 cuadros.

**[Leer la muestra gratis](https://leanpub.com/elartedemodelardatos/sample.pdf)** · [Comprarlo en Leanpub](https://leanpub.com/elartedemodelardatos) · [Edición en inglés](https://coforfe.github.io/the-art-of-modelling-data/)

<br clear="left">

## Paquetes de R

### [h2oplyr](https://github.com/coforfe/h2oplyr)

Manipulación de datos al estilo tidy sobre tablas remotas de H2O: seleccionar, filtrar, crear columnas, agregar, unir y cambiar de formato, con todo el trabajo en el clúster de H2O. Está en CRAN, con un tutorial en inglés.

```r
install.packages("h2oplyr")
```

[Código y guía en GitHub](https://github.com/coforfe/h2oplyr) · [CRAN](https://cran.r-project.org/package=h2oplyr)

### [shapiqR](https://github.com/coforfe/shapiqR)

¿Qué variables han movido una predicción, y cuáles lo han hecho juntas? Valores de Shapley e interacciones de cualquier orden, exactos en modelos de árboles. Es una versión en R, con núcleos en C++, de la biblioteca de Python [shapiq](https://github.com/mmschlk/shapiq).

```r
remotes::install_github("coforfe/shapiqR")
```

### [emeansRcpp](https://github.com/coforfe/emeansRcpp)

k-means para muchos datos, en pocas pasadas. Es una versión en R, con motor en C++, de e-means, el algoritmo por lotes que publicó Meta FAIR en 2026. El resultado es un objeto `kmeans`, así que el código escrito para `kmeans()` sigue funcionando.

```r
remotes::install_github("coforfe/emeansRcpp")
```

## Elecciones

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://coforfe.github.io/elecciones-generales-2026/"><img src="assets/elections.jpg" alt="Encuestas de 2024 a 2026, tendencia del agregador y resultado del 29 de noviembre de 2026 para PP, PSOE, VOX y SUMAR"></a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/coforfe/elecciones-generales-2026/blob/main/README.es.md">Las elecciones generales de 2026</a></h3>
<p>Once formas de estimar las mismas elecciones con R: MRP, raking, calibración, un agregador bayesiano de encuestas y escaños por provincia. Después, cada una se compara con el resultado del 29 de noviembre, también las que fallaron.</p>
<p><b><a href="https://coforfe.github.io/elecciones-generales-2026/">Leer el resumen</a></b> · <a href="https://github.com/coforfe/elecciones-generales-2026/blob/main/README.es.md">Aproximaciones, resultados y código</a></p>
</td>
</tr>
</table>

<sub>Hecho con modelos de Claude. Estimado antes de las elecciones y publicado después; los resultados se toman de Wikipedia.</sub>

## Textos en clave

Todos los estudios son reproducibles: el código, los datos y las fuentes están en su repositorio, junto con lo que sigue en duda.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/cartas-cifradas/blob/main/README.es.md"><img src="assets/letters.jpg" alt="Renglones de cartas en cifra de los siglos XVI y XVII"></a>
<h3><a href="https://github.com/coforfe/cartas-cifradas/blob/main/README.es.md">Cartas en clave, 1521-1897</a></h3>
<p>Correspondencia secreta de la historia de España: por qué se escribió cada carta, quién es quién y cómo se reconstruyó la clave. <b>Empieza por aquí</b>: enlaza con todas las cartas.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/anuncios-en-clave/blob/main/README.es.md"><img src="assets/notices.jpg" alt="Anuncio por palabras, en parte en clave, El Liberal, 1908"></a>
<h3><a href="https://github.com/coforfe/anuncios-en-clave/blob/main/README.es.md">Anuncios en clave en la prensa</a></h3>
<p>70 mensajes disfrazados, la mayoría de enamorados, publicados en periódicos españoles entre 1907 y 1913.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/voynich-decipherment-tests/blob/main/README.es.md"><img src="assets/voynich.jpg" alt="Folio 103r del manuscrito Voynich, con las palabras de un renglón recuadradas"></a>
<h3><a href="https://github.com/coforfe/voynich-decipherment-tests/blob/main/README.es.md">El manuscrito Voynich</a></h3>
<p>143 pruebas sobre qué es y qué no es el texto. Tiene estructura, pero no la de ninguna lengua probada. Sin descifrar.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/coforfe/libro-mudo-sacromonte/blob/main/README.es.md"><img src="assets/mute-book.jpg" alt="Lámina de plomo grabada con renglones de signos desconocidos"></a>
<h3><a href="https://github.com/coforfe/libro-mudo-sacromonte/blob/main/README.es.md">El Libro Mudo del Sacromonte</a></h3>
<p>Un libro de plomo hallado en Granada a finales del siglo XVI, con signos que nadie sabe leer. Transcrito y puesto a prueba. Sin descifrar.</p>
</td>
</tr>
</table>

<sub>Las transcripciones y lecturas están hechas con modelos de Claude y falta que las revise una persona experta.</sub>

## Historia

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://coforfe.github.io/castillo-olite-1939/"><img src="assets/castillo-olite.jpg" alt="Mapa de 1945 del puerto de Cartagena con el rumbo del Castillo Olite ante la batería de La Parajola"></a>
</td>
<td width="50%" valign="top">
<h3><a href="https://coforfe.github.io/castillo-olite-1939/">El hundimiento del Castillo Olite</a></h3>
<p>Cartagena, 7 de marzo de 1939: un cañón de costa hunde un barco con unos dos mil soldados franquistas a bordo. Recreación animada sobre un mapa de 1945, con lo que pasó antes y después en la ciudad. Cada escena cita sus fuentes, y ahora una voz lee los comentarios.</p>
<p><b><a href="https://coforfe.github.io/castillo-olite-1939/">Ver y escuchar</a></b> (10 minutos) · <a href="https://github.com/coforfe/castillo-olite-1939/blob/main/README.es.md">Fuentes y código</a></p>
</td>
</tr>
</table>

<sub>Hecha con modelos de Claude; falta que la revise un historiador.</sub>

## R y la comunidad

- **[Grupo de Usuarios de R de Madrid](https://github.com/coforfe/Grupo_R_Madrid)**: materiales de las reuniones desde 2021. [Apúntate en Meetup](https://www.meetup.com/grupo-de-usuarios-de-r-de-madrid/).
- **[Taller de tidymodels](https://github.com/coforfe/99_R_Barcelona_tidymodels)** y **[charla](https://github.com/coforfe/99_R_Barcelona_2023)** del congreso de R de Barcelona de 2023.
- **[Explicar un modelo de tidymodels](https://github.com/coforfe/99_tidymodels_explain_diabetes)**, con datos de diabetes.

## Contacto

[LinkedIn](https://es.linkedin.com/in/carlosortegafernandez) · [Dudas sobre el libro](https://github.com/coforfe/the-art-of-modelling-data/issues)

<sub>Imágenes: cartas y anuncio, Biblioteca Nacional de España, CC BY 4.0, recortadas. Voynich, Beinecke MS 408, Yale University Library, recortada y con marcas. Libro Mudo, G. A. Wiegers y P. S. van Koningsveld (Brill, 2023), <a href="https://doi.org/10.6084/m9.figshare.24138933.v1">figshare</a>, CC BY 4.0, recortada y con el contraste ajustado. Mapa de Cartagena, MTN50, primera edición, 1945, CC BY 4.0 ign.es, con la recreación dibujada encima.</sub>
