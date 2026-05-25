<link rel="stylesheet" href="./style.css">

<div class="ieee-page">

<!-- ================= JUDUL UTAMA ================= -->
<div class="ieee-title">Conference Paper Title*</div>
<div class="ieee-subtitle">*Note: Sub-titles are not captured in Xplore and should not be used</div>

<!-- ================= BLOK PENULIS (GRID 3 KOLOM) ================= -->
<div class="ieee-authors-grid">
  <!-- Baris 1 -->
  <div class="ieee-author">
    <div class="ieee-author-name">1<sup>st</sup> Given Name Surname</div>
    <div class="ieee-author-aff">
      dept. name of organization (of Aff.)<br>
      name of organization (of Aff.)<br>
      City, Country<br>
      email address or ORCID
    </div>
  </div>
  <div class="ieee-author">
    <div class="ieee-author-name">2<sup>nd</sup> Given Name Surname</div>
    <div class="ieee-author-aff">
      dept. name of organization (of Aff.)<br>
      name of organization (of Aff.)<br>
      City, Country<br>
      email address or ORCID
    </div>
  </div>
  <div class="ieee-author">
    <div class="ieee-author-name">3<sup>rd</sup> Given Name Surname</div>
    <div class="ieee-author-aff">
      dept. name of organization (of Aff.)<br>
      name of organization (of Aff.)<br>
      City, Country<br>
      email address or ORCID
    </div>
  </div>
  <!-- Baris 2 -->
  <div class="ieee-author">
    <div class="ieee-author-name">4<sup>th</sup> Given Name Surname</div>
    <div class="ieee-author-aff">
      dept. name of organization (of Aff.)<br>
      name of organization (of Aff.)<br>
      City, Country<br>
      email address or ORCID
    </div>
  </div>
  <div class="ieee-author">
    <div class="ieee-author-name">5<sup>th</sup> Given Name Surname</div>
    <div class="ieee-author-aff">
      dept. name of organization (of Aff.)<br>
      name of organization (of Aff.)<br>
      City, Country<br>
      email address or ORCID
    </div>
  </div>
  <div class="ieee-author">
    <div class="ieee-author-name">6<sup>th</sup> Given Name Surname</div>
    <div class="ieee-author-aff">
      dept. name of organization (of Aff.)<br>
      name of organization (of Aff.)<br>
      City, Country<br>
      email address or ORCID
    </div>
  </div>
</div>

<!-- ================= AREA KOLOM GANDA (DIMULAI LANGSUNG DI BAWAH PENULIS) ================= -->
<div class="ieee-columns">

<!-- ================= KOTAK ABSTRAK (BERADA DI KOLOM PERTAMA SEBELAH KIRI) ================= -->
<div class="ieee-abstract-section">
    <span class="ieee-abstract-title"><i>Abstract</i>—</span><span class="ieee-abstract-text">This document is a model and instructions for LaTeX. This and the IEEEtran.cls file define the components of your paper [title, text, heads, etc.]. \*CRITICAL: Do Not Use Symbols, Special Characters, Footnotes, or Math in Paper Title or Abstract.</span>
    <br><br>
    <span class="ieee-keywords-title"><i>Index Terms</i>—</span><span class="ieee-keywords-text">component, formatting, style, styling, insert</span>
</div>

## I. Introduction

This document is a model and instructions for LaTeX. Please observe the conference page limits.

## II. Ease of Use

### A. Maintaining the Integrity of the Specifications
The IEEEtran class file is used to format your paper and style the text. All margins, column widths, line spaces, and text fonts are prescribed; please do not alter them. You may note peculiarities. For example, the head margin measures proportionately more than is customary. This measurement and others are deliberate, using specifications that anticipate your paper as one part of the entire proceedings, and not as an independent document. Please do not revise any of the current designations.

## III. Prepare Your Paper Before Styling

Before you begin to format your paper, first write and save the content as a separate text file. Complete all content and organizational editing before formatting. Please note sections III-A–III-E below for more information on proofreading, spelling and grammar.

Keep your text and graphic files separate until after the text has been formatted and styled. Do not number text heads—LaTeX will do that for you.

### A. Abbreviations and Acronyms
Define abbreviations and acronyms the first time they are used in the text, even after they have been defined in the abstract. Abbreviations such as IEEE, SI, MKS, CGS, ac, dc, and rms do not have to be defined. Do not use abbreviations in the title or heads unless they are unavoidable.

### B. Units
* Use either SI (MKS) or CGS as primary units. (SI units are encouraged.) English units may be used as secondary units (in parentheses). An exception would be the use of English units as identifiers in trade, such as “3.5-inch disk drive”.
* Avoid combining SI and CGS units, such as current in amperes and magnetic field in oersteds. This often leads to confusion because equations do not balance dimensionally. If you must use mixed units, clearly state the units for each quantity that you use in an equation.
* Do not mix complete spellings and abbreviations of units: “Wb/m²” or “webers per square meter”, not “webers/m²”. Spell out units when they appear in text: “. . . a few henries”, not “. . . a few H”.
* Use a zero before decimal points: “0.25”, not “.25”. Use “cm³”, not “cc”.

### C. Equations
Number equations consecutively. To make your equations more compact, you may use the solidus ( / ), the exp function, or appropriate exponents. Italicize Roman symbols for quantities and variables, but not Greek symbols. Use a long dash rather than a hyphen for a minus sign. Punctuate equations with commas or periods when they are part of a sentence, as in:

<table style="width: 100%; border: none; margin: 6px 0; border-collapse: collapse; font-family: 'Times New Roman', serif; font-size: 10pt;">
    <tr>
        <td style="text-align: center; width: 90%; border: none; padding: 0; font-style: italic;">a + b = &gamma;</td>
        <td style="text-align: right; width: 10%; border: none; padding: 0;">(1)</td>
    </tr>
</table>

Be sure that the symbols in your equation have been defined before or immediately following the equation. Use “(1)”, not “Eq. (1)” or “equation (1)”, except at the beginning of a sentence: “Equation (1) is . . .”

### D. Figures and Tables
Positioning Figures and Tables: Place figures and tables at the top and bottom of columns. Avoid placing them in the middle of columns. Large figures and tables may span across both columns. Figure captions should be below the figures; table heads should be appear above the tables. Insert figures and tables after they are cited in the text. Use the abbreviation “Fig. 1”, even at the beginning of a sentence.

<div class="ieee-table-container">
    <div class="ieee-table-title">Table I<br>Table Type Styles</div>
    <table class="ieee-table">
        <thead>
            <tr>
                <th style="text-align: left;">Table Head</th>
                <th>Table Column Head</th>
                <th>Table Column Head</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td style="text-align: left;">Table text</td>
                <td>Table subhead</td>
                <td>Subhead</td>
            </tr>
            <tr class="last-row">
                <td style="text-align: left;">Table text</td>
                <td>Table content</td>
                <td>Content</td>
            </tr>
        </tbody>
    </table>
</div>

<div class="ieee-figure-container">
    <div class="ieee-figure-placeholder">[Insert Figure Image Here]</div>
    <div class="ieee-figure-caption"><i>Fig. 1.</i>  Figure Caption Example. Keterangan gambar diletakkan di bawah gambar dengan spasi yang rapat.</div>
</div>

<h2 class="references-heading">References</h2>

<div class="references-list">

<p>[1] G. Eason, B. Noble, and I. N. Sneddon, “On certain integrals of Lipschitz-Hankel type involving products of Bessel functions,” *Phil. Trans. Roy. Soc. London*, vol. A247, pp. 529–551, April 1955.</p>

<p>[2] J. Clerk Maxwell, *A Treatise on Electricity and Magnetism*, 3rd ed., vol. 2. Oxford: Clarendon, 1892, pp.68–73.</p>

<p>[3] I. S. Jacobs and C. P. Bean, “Fine particles, thin films and exchange anisotropy,” in *Magnetism*, vol. III, G. T. Rado and H. Suhl, Eds. New York: Academic, 1963, pp. 271–350.</p>

<p>[4] K. Elissa, “Title of paper if known,” unpublished.</p>

<p>[5] R. Nicole, “Title of paper with only first word capitalized,” *J. Name Stand. Abbrev.*, in press.</p>

</div>

</div>

<!-- ================= FOOTNOTE ================= -->
<div class="ieee-footnote">
  *Identify applicable funding agency here. If none, delete this.
</div>

</div>
