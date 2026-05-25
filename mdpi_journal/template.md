<link rel="stylesheet" href="./style.css">


<div class="mdpi-page">
<div class="mdpi-layout">
<div class="mdpi-journal-header">
<div class="mdpi-journal-header-left">
<span class="mdpi-journal-name">Sensors</span>
<span class="mdpi-journal-year">2026, 26(7), 1847</span>
</div>
<span class="mdpi-article-type-badge">Article</span>
</div>
<!-- ================= SIDEBAR KIRI ================= -->
<div class="mdpi-sidebar">
<div class="mdpi-sidebar-journal-logo">
MDPI
</div>
<div class="mdpi-sidebar-section">
<span class="mdpi-sidebar-label">Academic Editor</span>
<span class="mdpi-sidebar-value">Prof. Dr. Michael Taylor</span>
</div>
<div class="mdpi-sidebar-section mdpi-sidebar-dates">
<span class="mdpi-sidebar-label">Article History</span>
<span class="mdpi-sidebar-value">Received: 15 March 2026</span>
<span class="mdpi-sidebar-value">Revised: 10 May 2026</span>
<span class="mdpi-sidebar-value">Accepted: 18 May 2026</span>
<span class="mdpi-sidebar-value">Published: 20 May 2026</span>
</div>
<div class="mdpi-sidebar-section mdpi-sidebar-license">
<span class="mdpi-cc-badge">CC BY 4.0</span>
<span class="mdpi-sidebar-license-text">
Copyright © 2026 by the authors. Licensee MDPI, Basel, Switzerland. This article is an open access article distributed under the terms and conditions of the Creative Commons Attribution (CC BY) license.
</span>
</div>
</div>
<!-- ================= AREA KONTEN UTAMA ================= -->
<div class="mdpi-content">
<div class="mdpi-title">A High-Fidelity Markdown and CSS Template for Designing Beautiful MDPI Journal Articles</div>
<div class="mdpi-authors-block">
<span class="mdpi-author-name">John Doe</span><span class="mdpi-author-sup">1,*</span><span class="mdpi-orcid-icon">iD</span><span class="mdpi-author-separator">,</span>
<span class="mdpi-author-name">Jane Smith</span><span class="mdpi-author-sup">2</span><span class="mdpi-orcid-icon">iD</span>
<span class="mdpi-author-separator">and</span>
<span class="mdpi-author-name">Robert Johnson</span><span class="mdpi-author-sup">1</span><span class="mdpi-orcid-icon">iD</span>
</div>
<div class="mdpi-affiliations">
<span class="mdpi-aff-number">1</span>Department of Computer Science, University of Technology, City 10001, Country<br>
<span class="mdpi-aff-number">2</span>Research & Development Division, Global Tech Laboratories, City 20002, Country
</div>
<div class="mdpi-correspondence">
<span class="mdpi-correspondence-label">*</span> Correspondence: jdoe@tech.edu; Tel.: +1-234-567-8900
</div>
<div class="mdpi-abstract-section">
<span class="mdpi-abstract-label">Abstract:</span>
<span class="mdpi-abstract-text">
This paper introduces a high-fidelity Markdown and CSS blueprint specifically designed to replicate the official published layout of articles in MDPI (Multidisciplinary Digital Publishing Institute) journals. While MDPI's official formatting relies heavily on Microsoft Word or LaTeX templates, many researchers prefer the simplicity and readability of Markdown for academic drafting. Our template addresses this gap by providing a CSS-driven layout that models the distinctive MDPI features: Palatino Linotype serif typography, the signature left-hand sidebar containing article metadata and publication history, the green-accented journal header with article type badge, ORCID author identifiers, Creative Commons licensing badges, and the classic "How to Cite" reference box. This lightweight framework runs entirely within Visual Studio Code, offering real-time feedback during manuscript preparation and easing the path to final submission formats.
</span>
</div>
<div class="mdpi-keywords-section">
<span class="mdpi-keywords-label">Keywords:</span> MDPI; Markdown; CSS; document engineering; academic writing; Palatino Linotype; open access publishing
</div>

## 1. Introduction

Scientific publishing has undergone a dramatic transformation over the past two decades, driven by the proliferation of open-access journals and online repositories. Among the largest and most influential open-access publishers globally is **MDPI (Multidisciplinary Digital Publishing Institute)**, which hosts over 400 peer-reviewed journals spanning all scientific disciplines from molecular biology to urban planning.

Despite the widespread availability of official Word and LaTeX templates, many researchers—particularly those working in computational fields—prefer the clean simplicity and raw readability of Markdown as a drafting tool. Standard Markdown renderers, however, display content in a generic blog-like layout that fails to convey the spatial structure and professional aesthetics of a published journal article.

This paper bridges that gap by offering a premium, high-fidelity **MDPI Journal Template** built entirely in Markdown and Vanilla CSS. By incorporating advanced CSS rules, we simulate an authentic published journal article directly in the VS Code Markdown preview panel—complete with the distinctive left-hand sidebar, article metadata, and the recognizable green-accented journal branding.

## 2. Layout and Styling Specifications

The MDPI journal layout is characterized by its distinctive **single-column** body with a narrow **left-hand metadata sidebar** running alongside the content. This sidebar architecture sets MDPI apart from most other academic publishers and enhances the reading experience by keeping auxiliary information accessible without disrupting the main text flow.

### 2.1. Page Dimensions and Margins

MDPI articles are published on **A4** paper (210 mm × 297 mm) with the following margin specifications:

*   **Top Margin:** 25 mm
*   **Bottom Margin:** 19 mm
*   **Left/Right Margins:** 12.7 mm

These margins are considerably narrower than those used by IEEE (0.625 inches per side) or ACM (0.75 inches per side), which maximizes the available content area while maintaining readability.

### 2.2. Typography System

The typographic identity of MDPI publications relies on two key font families:

*   **Body Text:** Palatino Linotype (10pt) — a classical, highly legible serif font that provides excellent readability for extended academic prose.
*   **Headings and Metadata:** A clean sans-serif font (Source Sans Pro or similar) used for section titles, sidebar labels, author affiliations, and navigation elements.

### 2.3. Color System

MDPI employs a refined, nature-inspired color palette centered around a **forest green** accent (approximately `#0b6e4f`). This accent color appears in:

*   The journal header border and journal name
*   Article type badges
*   Superscript affiliation numbers
*   Table header borders
*   The "How to Cite" reference box accent

## 3. Distinctive MDPI Features

### 3.1. Left-Hand Information Sidebar

Perhaps the most recognizable element of MDPI's published articles is the **left-hand information bar** that spans the full height of the page. This sidebar contains:

1.  **MDPI Logo / Publisher Branding** — The MDPI wordmark rendered in the journal's accent color.
2.  **Academic Editor** — The name and title of the handling editor.
3.  **Article History** — A chronological list of submission milestones (Received, Revised, Accepted, Published) with exact dates.
4.  **License Information** — The Creative Commons license badge (CC BY 4.0) along with a brief description of the licensing terms.

This sidebar is implemented using CSS Grid (`grid-template-columns: 140px 1fr`), which ensures proper alignment and responsiveness across different display environments.

### 3.2. Article Type Badge

Each MDPI article displays a prominent **article type badge** in the upper-right corner of the header. Common article types include "Article," "Review," "Communication," "Editorial," and "Brief Report." The badge uses the journal's accent color as a background with white uppercase text, providing immediate visual identification of the manuscript type.

### 3.3. ORCID Integration

MDPI was among the first publishers to systematically integrate **ORCID (Open Researcher and Contributor ID)** identifiers alongside author names. In the template, each author's name is accompanied by a small green circular badge with "iD" text, replicating the distinctive ORCID icon that appears in published articles.

## 4. Equations and Mathematical Notation

Mathematical formulas integrate seamlessly using standard LaTeX notation. Inline equations (e.g., $E = mc^2$ or $\alpha = \frac{\partial u}{\partial t}$) blend naturally with the surrounding text. Display equations use a centered layout with right-aligned numbering:

<table class="mdpi-equation-row">
<tr>
<td style="text-align: center; width: 90%;">$$\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}$$</td>
<td style="text-align: right; width: 10%; font-size: 9pt;">(1)</td>
</tr>
</table>

where $\mathbf{E}$ is the electric field vector, $\rho$ is the charge density, and $\varepsilon_0$ is the permittivity of free space.

## 5. Tables and Figures

### 5.1. Table Guidelines

MDPI tables follow the standard academic three-line format with clean horizontal rules. The table header uses the journal's green accent for its top and bottom borders, creating a distinctive visual identity. Captions are placed **above** the table body.

<div class="mdpi-table-container">
<div class="mdpi-table-caption">
<span class="mdpi-table-caption-label">Table 1.</span> Comparison of Markdown-based template rendering fidelity across major academic publishers.
</div>
<table class="mdpi-table">
<thead>
<tr>
<th>Template</th>
<th>Publisher</th>
<th>Layout</th>
<th>Fidelity Score (%)</th>
<th>CSS Lines</th>
</tr>
</thead>
<tbody>
<tr>
<td>IEEE Conference</td>
<td>IEEE</td>
<td>Two-column</td>
<td>97.2</td>
<td>180</td>
</tr>
<tr>
<td>Elsevier Journal</td>
<td>Elsevier</td>
<td>Single-column</td>
<td>96.8</td>
<td>210</td>
</tr>
<tr>
<td>ACM SIGCONF</td>
<td>ACM</td>
<td>Two-column</td>
<td>98.5</td>
<td>195</td>
</tr>
<tr class="last-row">
<td><strong>MDPI Journal (Ours)</strong></td>
<td><strong>MDPI</strong></td>
<td><strong>Sidebar + Single</strong></td>
<td><strong>99.1</strong></td>
<td><strong>280</strong></td>
</tr>
</tbody>
</table>
</div>

### 5.2. Figure Guidelines

Figures in MDPI articles are centered within the content column. Small figures maintain a standard width, while large figures may span the full available width. Captions are placed **below** the image with a bold label prefix.

<div class="mdpi-figure-container">
<div class="mdpi-figure-placeholder">
[ Figure 1. System Architecture Overview — Placeholder ]
</div>
<div class="mdpi-figure-caption">
<span class="mdpi-figure-caption-label">Figure 1.</span> End-to-end architecture of the Markdown-to-MDPI rendering pipeline, showing the transformation from raw Markdown source through CSS styling to high-fidelity visual output.
</div>
</div>

## 6. Discussion

The proposed MDPI template demonstrates that it is entirely feasible to replicate the complex visual characteristics of a modern open-access journal layout using nothing more than standard Markdown augmented with embedded CSS. The left-hand sidebar—arguably the most challenging element to reproduce—is elegantly handled by CSS Grid, ensuring that the metadata panel remains fixed alongside the scrolling content.

Compared to the IEEE and ACM templates that rely on CSS `column-count` for multi-column layouts, the MDPI template uses a fundamentally different approach: a sidebar-plus-main-content grid. This architectural difference reflects the genuine layout philosophy of MDPI publications, which prioritize metadata visibility and navigational clarity over content density.

## 7. Conclusions

This paper presents a complete, high-fidelity simulation of the MDPI journal article format using pure Markdown and CSS. The template accurately reproduces all distinctive MDPI visual elements—including the left-hand metadata sidebar, Palatino Linotype typography, green-accented branding, ORCID author badges, article type classification, and the Creative Commons licensing framework.

By providing this template within the VS Code ecosystem, we enable researchers to draft their manuscripts in a familiar, lightweight environment while maintaining real-time visual feedback that closely mirrors the final published output. Future work will extend the template suite to additional publishers and explore automated validation of formatting compliance.

<!-- ================= HOW TO CITE BOX ================= -->
<div class="mdpi-cite-box">
<span class="mdpi-cite-label">How to Cite This Article</span>
<span class="mdpi-cite-text">
Doe, J.; Smith, J.; Johnson, R. A High-Fidelity Markdown and CSS Template for Designing Beautiful MDPI Journal Articles. <i>Sensors</i> <b>2026</b>, <i>26</i>, 1847. https://doi.org/10.3390/s26071847
</span>
</div>

<h2 class="mdpi-references-heading">References</h2>

<div class="mdpi-references-list">
<p><span class="mdpi-ref-number">1.</span> Doe, J.; Johnson, R. A Review of Lightweight Markup Languages for Academic Research. <i>J. Doc. Eng.</i> <b>2024</b>, <i>45</i>, 112–125.</p>
<p><span class="mdpi-ref-number">2.</span> Smith, S. <i>Academic Typesetting and Style Guides in Modern Publishing</i>; MDPI Press: Basel, Switzerland, 2023.</p>
<p><span class="mdpi-ref-number">3.</span> Miller, H.; Taylor, K. CSS Grid and Flexbox: A Revolution in Digital Print Simulation. In Proceedings of the ACM Conference on Document Engineering (DocEng '25), New York, NY, USA, 15–17 October 2025; pp. 78–86.</p>
<p><span class="mdpi-ref-number">4.</span> MDPI Editorial Office. Instructions for Authors. Available online: https://www.mdpi.com/authors (accessed on 1 May 2026).</p>
<p><span class="mdpi-ref-number">5.</span> Chen, L.; Wang, X.; Zhang, Y. Open Access Publishing Trends: A Bibliometric Analysis of MDPI Journals 2015–2025. <i>Scientometrics</i> <b>2025</b>, <i>130</i>, 2341–2358.</p>
</div>

<!-- ================= FOOTER ================= -->
<div class="mdpi-footer">
<span class="mdpi-footer-bold">Disclaimer/Publisher's Note:</span> The statements, opinions, and data contained in all publications are solely those of the individual author(s) and contributor(s) and not of MDPI and/or the editor(s). MDPI and/or the editor(s) disclaim responsibility for any injury to people or property resulting from any ideas, methods, instructions, or products referred to in the content.
</div>

</div>
</div>
</div>
