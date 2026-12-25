---
title: "From DC to THz: Research Highlights on AC Contact Resistance in Thin-Film Transistors"
date: 2026-12-24
last_modified_at: 2026-12-25
schema_type: "BlogPosting"
category: "Electronic Materials"
type: "Publication-based Research Highlight"
summary: "A research highlight on the progression from anisotropic DC contact resistance to terahertz metal–semiconductor interfaces, celebrating a new paper accepted by Applied Physics Reviews."
tags: ["AC contact resistance", "terahertz electronics", "thin-film transistors", "metal-semiconductor contacts", "current crowding", "skin effect", "anisotropic conductivity", "Maxwell equations"]
image: "/assets/img/articles/ac-contact-resistance-tutorial.svg"
image_alt: "Original conceptual diagram showing field redistribution at a metal–semiconductor junction and the bulk-reference resistance extraction."
featured: false
journal: "Applied Physics Reviews"
source_year: 2026
source_status: "Research highlight · Related paper accepted by Applied Physics Reviews"
source_link_label: "Read arXiv:2612.32468"
source_url: "https://arxiv.org/html/2612.32468v1"
source_paper: "AC Contact Resistance of Metal-Semiconductor Interface at THz Frequency for Thin-Film Transistors"
source_authors: "M. A. Faisal and Chun Yun Kee and Peng Zhang and L. K. Ang"
publication_based: true
rogue_scholar: true
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
scholar_abstract: "Electrical contacts in thin-film transistors couple material conductivity, device geometry, and electromagnetic field redistribution. This research perspective introduces the transition from anisotropic steady-state charge transport to frequency-dependent contact impedance at terahertz frequencies using basic conservation laws, material-response relations, and terminal impedance definitions. It connects the recent AC contact-resistance study accepted by Applied Physics Reviews with earlier investigations of DC spreading resistance, current crowding, and contact modeling in two-dimensional materials."
scholarly_references:
  - "M. A. Faisal, C. Y. Kee, P. Zhang, and L. K. Ang, AC Contact Resistance of Metal-Semiconductor Interface at THz Frequency for Thin-Film Transistors, arXiv:2612.32468v1 (2026), accepted by Applied Physics Reviews. https://arxiv.org/abs/2612.32468v1"
  - "M. A. Faisal and P. Zhang, Impact of Anisotropic Conductivity on Current Crowding and Spreading Resistance in Vertical Contacts to 2D Thin Films, ACS Applied Electronic Materials 8, 854–864 (2026). DOI: 10.1021/acsaelm.5c02130."
  - "M. A. Faisal and P. Zhang, Exact field Solution of Contact Resistance in Anisotropic 2D Transistors with Experimental Benchmarking, 2026 Device Research Conference (DRC), pp. 1–2 (2026). DOI: 10.1109/DRC69467.2026.11779869."
  - "M. A. Faisal and P. Zhang, Anisotropic Charge Transport and Current Crowding in Vertical Thin-Film Contacts with 2D Layered Materials, 16th MIPSE Graduate Student Symposium (2025). https://mipse.umich.edu/files/16th_Graduate_Symposium_Booklet_v05.pdf#page=27"
related_prior_title: "Impact of Anisotropic Conductivity on Current Crowding and Spreading Resistance in Vertical Contacts to 2D Thin Films"
related_prior_doi: "10.1021/acsaelm.5c02130"
related_prior_url: "https://doi.org/10.1021/acsaelm.5c02130"
related_ieee_title: "Exact field Solution of Contact Resistance in Anisotropic 2D Transistors with Experimental Benchmarking"
related_ieee_doi: "10.1109/DRC69467.2026.11779869"
related_ieee_url: "https://doi.org/10.1109/DRC69467.2026.11779869"
related_scholarly_publications:
  - title: "Anisotropic Charge Transport and Current Crowding in Vertical Thin-Film Contacts with 2D Layered Materials"
    url: "https://mipse.umich.edu/files/16th_Graduate_Symposium_Booklet_v05.pdf#page=27"
---

## Abstract

Electrical contacts in thin-film transistors couple material conductivity, device geometry, and electromagnetic field redistribution. This research perspective introduces the transition from anisotropic steady-state charge transport to frequency-dependent contact impedance at terahertz frequencies using basic conservation laws, material-response relations, and terminal impedance definitions. It connects the recent AC contact-resistance study accepted by Applied Physics Reviews with earlier investigations of DC spreading resistance, current crowding, and contact modeling in two-dimensional materials.

## Research overview

I am pleased to share that our paper, **AC Contact Resistance of Metal-Semiconductor Interface at THz Frequency for Thin-Film Transistors**, has been accepted by *Applied Physics Reviews* [<a href="#ref-1">1</a>]. This work is part of our ongoing investigation into how electrical interfaces influence the performance of emerging electronic devices.

[Read the arXiv preprint](https://arxiv.org/abs/2612.32468v1) · [View the full paper](https://arxiv.org/html/2612.32468v1)

## Why contact resistance matters at high frequencies

As electronic devices become smaller and operate at higher frequencies, the interface between a metal contact and a semiconductor can significantly influence device performance. Understanding that interface is especially important for thin-film transistors, advanced two-dimensional materials, and potential terahertz applications.

While DC contact resistance has received considerable attention, the transition to rapidly oscillating electromagnetic fields raises additional questions about how current distributes within materials and how the contact response should be characterized.

Our new research addresses this broader challenge through a field-based perspective. One motivation is to understand why an effective contact-resistance contribution extracted at high frequency can differ substantially from its DC counterpart. The paper examines this question for relevant metal–semiconductor contact geometries; readers interested in the complete formulation and findings should consult the original study [<a href="#ref-1">1</a>].

## A field-based perspective: DC to AC transport

### Steady-state current flow

For a linear conducting material, the local current density is related to the electric field by Ohm's law. In an anisotropic film, the conductivity is a tensor, so current and electric field need not point in the same direction. In steady state, charge conservation implies

$$
\mathbf{J}_{\mathrm{DC}}=\boldsymbol{\sigma}\mathbf{E},
\qquad
\nabla\cdot\mathbf{J}_{\mathrm{DC}}=0.
$$

Using the electrostatic relation $\mathbf{E}=-\nabla\phi$, these expressions lead to the standard conduction equation

$$
\nabla\cdot\left(\boldsymbol{\sigma}\nabla\phi\right)=0.
$$

Even a simple vertical contact can produce a nonuniform current distribution because the in-plane and out-of-plane conductivities of a layered material may differ significantly. This is the physical motivation for our earlier work on anisotropic DC contacts [<a href="#ref-2">2</a>–<a href="#ref-4">4</a>].

### Electromagnetic response at high frequency

At higher frequencies, an oscillating field drives both conduction and displacement current. For harmonic time dependence $e^{j\omega t}$, the total current density in a linear material is

$$
\mathbf{J}_{\mathrm{total}}
=
\boldsymbol{\sigma}(\omega)\mathbf{E}
+
j\omega\mathbf{D}.
$$

Here $\omega=2\pi f$ is the angular frequency, $\boldsymbol{\sigma}(\omega)$ is the frequency-dependent conductivity tensor, and $\mathbf{D}$ is the electric displacement field. The two contributions need not be in phase, so an interface can have a significantly different electromagnetic response from its steady-state conduction behavior.

### Resistance and impedance

The terminal voltage and current of a harmonic excitation are related through the complex impedance:

$$
Z(\omega)=\frac{V(\omega)}{I(\omega)}
=R(\omega)+jX(\omega).
$$

The real part represents the resistive response, whereas the imaginary part represents the reactive response. In an AC contact problem, interpreting an extracted resistance also requires specifying which reference impedances are subtracted from the connected-device impedance. A negative *difference* relative to a passive reference does not, by itself, imply that the device generates power.

These foundational relationships explain why DC transport models alone cannot describe every high-frequency interface effect. They provide a conceptual background for the recent metal–semiconductor contact study [<a href="#ref-1">1</a>], while the publication itself presents the detailed field solutions and calculated results.

## Building on our earlier contact-resistance research

This new publication continues a series of research efforts on transport and interfaces:

- **Anisotropic DC transport.** Our journal article in *ACS Applied Electronic Materials* examined the influence of directional conductivity, finite geometry, and current crowding on the spreading resistance of vertical thin-film contacts [<a href="#ref-2">2</a>].
- **Field solutions for 2D transistors.** Our contribution to the 2026 Device Research Conference explored contact resistance in anisotropic transistors and the connection between field-based modeling and experimental benchmarks [<a href="#ref-3">3</a>].
- **Layered materials and current crowding.** Our contribution to the 16th Michigan Institute for Plasma Science and Engineering (MIPSE) Graduate Student Symposium highlighted the relationship between anisotropic charge transport and current redistribution in vertical electrical contacts [<a href="#ref-4">4</a>].

Together, these publications illustrate a progression from DC conduction and spreading resistance toward frequency-dependent electromagnetic contact modeling. They also underline the importance of considering both material properties and device geometry when evaluating electronic interfaces.

## Read the original research

**This post is a research highlight and independently written science communication article, not a reproduction, preprint, or substitute for the accepted journal manuscript.**

## References

<ol class="article-references">
  <li id="ref-1">
    <strong>M. A. Faisal, Chun Yun Kee, Peng Zhang, and L. K. Ang</strong>,
    “AC Contact Resistance of Metal-Semiconductor Interface at THz Frequency for Thin-Film Transistors,”
    <em>Applied Physics Reviews</em>, accepted (2026). arXiv:2612.32468.
    <br>
    <a href="https://arxiv.org/abs/2612.32468v1">arXiv record</a> · <a href="https://arxiv.org/pdf/2612.32468v1">Preprint PDF</a>
  </li>
  <li id="ref-2">
    <strong>M. A. Faisal and P. Zhang</strong>,
    “Impact of Anisotropic Conductivity on Current Crowding and Spreading Resistance in Vertical Contacts to 2D Thin Films,”
    <em>ACS Applied Electronic Materials</em>, vol. 8, no. 2, pp. 854–864, 2026.
    <br>
    <a href="https://doi.org/10.1021/acsaelm.5c02130">DOI: 10.1021/acsaelm.5c02130</a> ·
    <a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=Q94cxr4AAAAJ&amp;citation_for_view=Q94cxr4AAAAJ:hqOjcs7Dif8C">Google Scholar</a>
  </li>
  <li id="ref-3">
    <strong>M. A. Faisal and P. Zhang</strong>,
    “Exact field Solution of Contact Resistance in Anisotropic 2D Transistors with Experimental Benchmarking,”
    <em>2026 Device Research Conference (DRC)</em>, pp. 1–2, 2026.
    <br>
    <a href="https://doi.org/10.1109/DRC69467.2026.11779869">DOI: 10.1109/DRC69467.2026.11779869</a> ·
    <a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=Q94cxr4AAAAJ&amp;citation_for_view=Q94cxr4AAAAJ:Zph67rFs4hoC">Google Scholar</a>
  </li>
  <li id="ref-4">
    <strong>M. A. Faisal and P. Zhang</strong>,
    “Anisotropic Charge Transport and Current Crowding in Vertical Thin-Film Contacts with 2D Layered Materials,”
    <em>16th MIPSE Graduate Student Symposium</em>, 2025.
    <br>
    <a href="https://mipse.umich.edu/files/16th_Graduate_Symposium_Booklet_v05.pdf#page=27">Symposium abstract booklet</a> ·
    <a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=Q94cxr4AAAAJ&amp;citation_for_view=Q94cxr4AAAAJ:UebtZRa9Y70C">Google Scholar</a>
  </li>
</ol>

<small>The CC BY 4.0 license for this post applies only to the independently written website content and its original illustration, not to the linked publications or manuscripts.</small>
