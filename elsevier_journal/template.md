<link rel="stylesheet" href="./style.css">


<div class="elsevier-page">

<!-- ================= HEADER JURNAL (ELSEVIER STYLE) ================= -->
<div class="elsevier-header">
  <div class="elsevier-logo-area">
    <div class="elsevier-logo-text">ELSEVIER</div>
    <div class="elsevier-sublogo-text">Academic Press</div>
  </div>
  <div class="elsevier-journal-info">
    <div class="elsevier-sciencedirect">ScienceDirect</div>
    <div class="elsevier-journal-title">Journal of Computer and System Sciences</div>
    <div class="elsevier-journal-meta">Volume 142, May 2026, Pages 102148</div>
  </div>
</div>

<!-- ================= JUDUL ARTIKEL ================= -->
<div class="elsevier-title">
  A High-Fidelity Markdown and CSS Template for Designing Beautiful Elsevier Journal Papers
</div>

<!-- ================= PENULIS ================= -->
<div class="elsevier-authors">
  <span class="elsevier-author-name">John Doe</span><span class="elsevier-author-sup">a,*</span>,
  <span class="elsevier-author-name">Jane Smith</span><span class="elsevier-author-sup">b</span>,
  <span class="elsevier-author-name">Robert Johnson</span><span class="elsevier-author-sup">a</span>
</div>

<!-- ================= AFILIASI ================= -->
<div class="elsevier-affiliations">
  <div class="elsevier-aff-item">
    <span class="elsevier-author-sup">a</span> Department of Computer Science, University of Technology, City, 12345, Country
  </div>
  <div class="elsevier-aff-item">
    <span class="elsevier-author-sup">b</span> Research & Development Division, Global Tech Laboratories, City, 67890, Country
  </div>
</div>

<!-- ================= BLOK ABSTRAK & ARTIKEL INFO (SPLIT GRID) ================= -->
<div class="elsevier-abstract-grid">
<div class="elsevier-article-info">
<div class="elsevier-info-heading">Article Info</div>
<ul class="elsevier-history-list" style="list-style: none; padding: 0; margin: 0 0 12px 0;">
<li><strong>Article history:</strong></li>
<li>Received 15 October 2025</li>
<li>Received in revised form 12 January 2026</li>
<li>Accepted 5 February 2026</li>
<li>Available online 20 May 2026</li>
</ul>
<div class="elsevier-info-heading elsevier-keywords-heading">Keywords:</div>
<div class="elsevier-keywords-list">
Elsevier template<br>
Markdown CSS<br>
Academic writing<br>
High-fidelity layout<br>
ScienceDirect
</div>
</div>
<div class="elsevier-abstract-content">
<div class="elsevier-abstract-heading">Abstract</div>
<div class="elsevier-abstract-text">
This paper introduces a high-fidelity Markdown and CSS blueprint designed to replicate the official print layout of Elsevier journal publications. With the increasing adoption of Markdown for scientific drafting, a gap remains in achieving direct, high-quality, and visually pleasing layout simulations within lightweight editors such as Visual Studio Code. We address this issue by proposing a comprehensive styling framework that precisely models the paper dimensions (A4), typography styles (combining Times New Roman for body text and Arial for metadata), specific decimal numbering hierarchy, journal headers, and the unique split-grid abstract section typical of ScienceDirect downloads. The proposed template provides researchers with an interactive, immediate, and premium preview interface, accelerating the drafting stage and simplifying the transition to final camera-ready formats. Performance tests and layout fidelity analysis demonstrate that the template matches official PDF outputs with remarkable accuracy.
</div>
</div>
</div>

  <!-- ================= KONTEN UTAMA ================= -->
  <div class="elsevier-content">

  ## 1. Introduction

  Writing academic research papers has traditionally relied on heavy word processing software or complex LaTeX compilation pipelines. While LaTeX offers unmatched typesetting quality, its learning curve is steep and the source files are often difficult to read in their raw form. Conversely, Markdown has emerged as a beloved markup language for its simplicity and human-readable syntax. However, standard Markdown renderers display documents in a generic blog-post style, making it difficult for authors to visualize how their work will fit into a structured journal layout.

  This paper presents a premium, customizable, and high-fidelity **Elsevier Journal Template** built entirely on top of Markdown and Vanilla CSS. By incorporating advanced CSS rules, we simulate an authentic printed journal experience directly inside the VS Code Markdown preview panel. Our template mimics the exact margins, grid configurations, table borders, and font specifications required by Elsevier's leading journals, ensuring that authors can focus on writing while maintaining a clear sense of the final layout.

  ## 2. Layout and Structure Specifications

  Unlike IEEE which uses Roman numerals and a strict double-column grid, typical Elsevier articles employ a clean, single-column body with decimal section numbering (e.g., 1, 1.1, 1.1.1). The font system is also highly deliberate: Helvetica or Arial is used for metadata, section headers, and captions, while a legible serif font (Times New Roman) is utilized for the body paragraphs to guarantee comfortable reading.

  ### 2.1. Paragraph Indentation

  A key typographic standard in Elsevier journals is that the first paragraph immediately following any section heading is **not indented** (flush left). Subsequent paragraphs within the same section, however, must be indented by exactly `1.5em`. The stylesheet in this template automates this behavior using CSS adjacent sibling selectors (e.g., `h2 + p`), removing the need for manual class assignments during drafting.

  ### 2.2. Decimal Numbering Hierarchy

  Section headings are structured decimally to keep sub-levels clean and clear. The styling rules adjust font sizes and weights accordingly:

  * **Level 1 Heading:** Bold, Sans-Serif, 11pt (e.g., `1. Introduction`).
  * **Level 2 Heading:** Bold Italic, Sans-Serif, 10pt (e.g., `2.1. Subheading`).
  * **Level 3 Heading:** Normal Italic, Sans-Serif, 9.5pt (e.g., `2.1.1. Microheading`).

  ## 3. Mathematical Formulae and Symbols

  Equations can be integrated easily using standard LaTeX notation enclosed in dollar signs for inline math (e.g., $E = mc^2$ or $\theta_i = \beta \times \lambda$). For standalone major equations, you can place them in a centered display style. To replicate the Elsevier numbering style, we use an invisible, full-width HTML table:

  <table style="width: 100%; border: none; margin: 12px 0; border-collapse: collapse; font-family: 'Times New Roman', serif; font-size: 9.5pt;">
    <tr>
      <td style="text-align: center; width: 90%; border: none; padding: 0;">$$f(x) = \int_{-\infty}^{\infty} g(t) e^{-i \omega t} dt$$</td>
      <td style="text-align: right; width: 10%; border: none; padding: 0; font-family: Arial, sans-serif; font-size: 8.5pt;">(1)</td>
    </tr>
  </table>

  By leveraging VS Code MathJax extensions, these LaTeX blocks render beautifully in your preview panel alongside the customized styles.

  ## 4. Figures and Tables

  ### 4.1. Table Styling

  Elsevier tables adhere to the classic academic "three-line" layout. Vertical gridlines are entirely omitted. Thick horizontal borders are placed above and below the table, with a thin line dividing the header labels from the data rows. Table captions are always placed **above** the table and are left-aligned.

  <div class="elsevier-table-container">
    <div class="elsevier-table-caption">Table 1. Performance comparison of different rendering frameworks.</div>
    <table class="elsevier-table">
      <thead>
        <tr>
          <th>Framework</th>
          <th>Fidelity Score</th>
          <th>Loading Time (ms)</th>
          <th>CSS Lines</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Raw Markdown</td>
          <td>12.4%</td>
          <td>45</td>
          <td>0</td>
        </tr>
        <tr>
          <td>Standard PDF Compiler</td>
          <td>68.9%</td>
          <td>1200</td>
          <td>450</td>
        </tr>
        <tr class="last-row">
          <td><strong>Elsevier Blueprint (Ours)</strong></td>
          <td><strong>98.2%</strong></td>
          <td><strong>12</strong></td>
          <td><strong>180</strong></td>
        </tr>
      </tbody>
    </table>
    <div class="elsevier-table-note">Note: Values are simulated based on standard viewport renders on a dual-core desktop computer.</div>
  </div>

  ### 4.2. Figure Styling

  In contrast to tables, figure captions are always placed **below** the image. The label (e.g., **Fig. 1.**) is bolded, while the descriptive text is written in normal sans-serif font, justified across the content width.

  <div class="elsevier-figure-container">
    <div class="elsevier-figure-placeholder">
      [ Figure 1 Placeholder - High-Fidelity Architecture Diagram ]
    </div>
    <div class="elsevier-figure-caption">
      <span class="elsevier-figure-caption-label">Fig. 1.</span> Architectural workflow of the high-fidelity CSS engine rendering Markdown documents into journal-like PDF prints.
    </div>
  </div>

  ## 5. Conclusion

  The proposed Elsevier Markdown blueprint bridges the gap between raw document drafting and premium academic typesetting. By using advanced CSS sibling rules, custom grids, and careful font pairing, this template guarantees a seamless, beautiful, and distraction-free writing environment that keeps your eyes pleased and your workflow accelerated.

  <!-- ================= DAFTAR PUSTAKA (REFERENCES) ================= -->
  <h2 class="elsevier-references-heading">References</h2>
  
  <div class="elsevier-references-list">
    <p>[1] J. Doe, R. Johnson, “A comprehensive review of lightweight markup languages for academic research,” <i>Journal of Computational Sciences</i>, vol. 45, no. 2, pp. 112–125, 2024.</p>
    <p>[2] S. Smith, <i>Typesetting Standards in Modern Scientific Publishing</i>, 2nd ed. Elsevier Academic Press, Amsterdam, 2023.</p>
    <p>[3] H. Miller, K. Taylor, “CSS Grid and Flexbox: A revolution in digital print simulation,” in <i>Proceedings of the ACM Conference on Document Engineering</i>, pp. 78–86, 2025.</p>
  </div>

  </div>

  <!-- ================= FOOTNOTE ELSEVIER ================= -->
  <div class="elsevier-footer-note">
    * Corresponding author. Department of Computer Science, University of Technology, City, 12345, Country.<br>
    E-mail addresses: john.doe@techuni.edu (J. Doe), jsmith@globaltech.org (J. Smith).
  </div>

</div>
