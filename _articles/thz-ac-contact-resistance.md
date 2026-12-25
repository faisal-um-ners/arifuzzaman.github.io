---
title: "From DC to THz: A Field-Solution Tutorial on AC Contact Resistance"
date: 2026-12-24
category: "Electronic Materials"
type: "Publication-based Research Article"
summary: "A field-based explanation of frequency-dependent contact resistance in thin-film transistors, from anisotropic DC transport to the negative AC contact-resistance regime predicted at THz frequencies."
tags: ["AC contact resistance", "terahertz electronics", "thin-film transistors", "metal-semiconductor contacts", "current crowding", "skin effect", "anisotropic conductivity", "Maxwell equations"]
image: "/assets/img/articles/ac-contact-resistance-tutorial.svg"
image_alt: "Original conceptual diagram showing field redistribution at a metal–semiconductor junction and the bulk-reference resistance extraction."
featured: false
journal: "Applied Physics Reviews"
source_year: 2026
source_status: "Based on a paper accepted by Applied Physics Reviews"
source_link_label: "Read arXiv:2612.32468"
source_url: "https://arxiv.org/html/2612.32468v1"
source_paper: "AC Contact Resistance of Metal-Semiconductor Interface at THz Frequency for Thin-Film Transistors"
source_authors: "M. A. Faisal and Chun Yun Kee and Peng Zhang and L. K. Ang"
publication_based: true
rogue_scholar: true
license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/"
scholar_abstract: "This research perspective connects steady-state contact resistance in anisotropic thin films to the frequency-dependent electromagnetic response of metal–semiconductor junctions. It explains why the real part of an extracted edge-contact impedance can fall below zero without implying an active or power-generating device, describes the role of the material response and interface capacitance, and discusses the different reference convention used for vertical contacts. The discussion draws on analytical field solutions, finite-element benchmarks, and prior DC contact-resistance studies."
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

This research perspective connects steady-state contact resistance in anisotropic thin films to the frequency-dependent electromagnetic response of metal–semiconductor junctions. It explains why the real part of an extracted edge-contact impedance can fall below zero without implying an active or power-generating device, describes the role of the material response and interface capacitance, and discusses the different reference convention used for vertical contacts. The discussion draws on analytical field solutions, finite-element benchmarks, and prior DC contact-resistance studies.

*Cover: original conceptual illustration prepared for this tutorial. This independent explanation does not reproduce the manuscript’s text, figures, tables, or simulation curves.*

## From DC current crowding to THz contact resistance

Contact resistance is a particularly important limitation as thin-film transistor (TFT) dimensions shrink. Even when two materials form an ideal interface, the redistribution of current near the contact can contribute to the resistance extracted from terminal measurements.

Our 16th MIPSE Graduate Student Symposium contribution [4] introduced the problem of current redistribution in layered materials. In our subsequent DC journal study [2], we derived field solutions for finite planar and cylindrical contacts in anisotropic layered materials. The conductivity tensor and boundary conditions determine where the current flows:

$$
\nabla\cdot(\boldsymbol{\sigma}\nabla\Phi)=0,
\qquad
\mathbf{J}=-\boldsymbol{\sigma}\nabla\Phi.
$$

For top-contacted two-dimensional transistors, our 2026 Device Research Conference (DRC) paper [3] extended the field-based perspective to contact resistance in an anisotropic transistor geometry and compared its predictions with published measurements.

These investigations motivate a new question: what happens when the current oscillates so rapidly that displacement current and electromagnetic field penetration can no longer be neglected?

## Moving from a potential equation to Maxwell's equations

Consider harmonic excitation with time dependence $e^{j\omega t}$. For an isotropic material in the new AC model [1], the frequency-dependent conduction response is described by the Drude conductivity,

$$
\sigma_{\mathrm D}(\omega)=
\frac{\sigma_{\mathrm{dc}}}{1+j\omega\tau},
$$

where $\tau$ is the carrier relaxation time. Combining the conduction and displacement currents gives

$$
\eta(\omega)=
\sigma_{\mathrm D}(\omega)+j\omega\epsilon_0\epsilon_b(\omega).
$$

The field problem therefore depends on complex material properties, not just a DC conductivity. In a homogeneous slab, Maxwell's equations lead to

$$
\nabla^2\mathbf E+\kappa^2\mathbf E=0,
\qquad
\kappa^2=-j\omega\mu\eta(\omega).
$$

This introduces a frequency-dependent field penetration scale. Two adjacent materials can have very different current profiles even when they carry the same total terminal current. Connecting them requires satisfying the electromagnetic boundary conditions, which redistributes those fields at their interface.

## Deriving a reference impedance from the fields

Consider a symmetric slab with thickness $2d$, width $W$, and length $L$. Assume the longitudinal field depends only on the transverse coordinate $y$. The field equation becomes

$
\frac{d^2 E_z}{dy^2}+\kappa^2 E_z=0.
$

Symmetry at the midplane eliminates the odd solution, so $E_z(y)=A\cos(\kappa y)$. The total current through the cross-section determines the amplitude:

$
I=W\int_{-d}^{d}\eta E_z(y)\,dy
=\frac{2W\eta A}{\kappa}\sin(\kappa d).
$

With the surface-terminal convention, $V=LE_z(d)$. Eliminating $A$ gives

$
Z_{\mathrm{bulk}}
=\frac{L\kappa}{2W\eta}\cot(\kappa d).
$

In the thin or weak-penetration-correction limit $|\kappa d|\ll1$, use $\cot(\kappa d)\approx1/(\kappa d)$ to obtain

$
Z_{\mathrm{bulk}}\approx\frac{L}{2dW\eta}.
$

Taking $\omega\rightarrow0$, so that $\eta\rightarrow\sigma_{\mathrm{dc}}$, recovers the familiar DC bulk resistance $L/(\sigma_{\mathrm{dc}} A_{\rm cs})$, where $A_{\rm cs}=2dW$. This is a useful verification of the field formulation.

The isolated reference slabs must be evaluated at the same frequency as the connected junction with compatible terminal definitions. A DC bulk reference alone cannot isolate the AC contact contribution.

## What does negative AC contact resistance actually mean?

For the lateral contact in [1], the extracted contact impedance is defined relative to two separate bulk impedances:

$$
Z_c(\omega)=Z_{\mathrm{connected}}(\omega)
-Z_{\mathrm{bulk,A}}(\omega)-Z_{\mathrm{bulk,B}}(\omega),
$$

$$
R_c(\omega)=\operatorname{Re}\left[Z_c(\omega)\right].
$$

A negative value means that the connected structure has a smaller real terminal impedance than the sum of the chosen bulk reference impedances at that frequency.

For example, suppose the separately evaluated resistances are $30~\Omega$ and $70~\Omega$, while the connected structure has a resistance of $95~\Omega$. The extracted contact resistance is $-5~\Omega$, even though the connected device still has a positive resistance. This arithmetic example is illustrative, not a simulated result.

**Negative extracted contact resistance is not negative differential resistance, gain, or generation of electrical power.** It represents a reduction relative to a specified reference state in a passive structure.

Our recent AC study predicts this regime for selected metal–semiconductor parameters and tests the field model against electromagnetic finite-element simulations [1]. Detailed computed spectra and parameter sweeps can be found in the original paper.

## How a finite interface barrier changes the response

An ideal Ohmic junction is a useful starting point, but actual metal–semiconductor interfaces may have a finite small-signal barrier resistance. In [1] the barrier is represented by a parallel resistance and capacitance per unit area:

$$
Z_B'(\omega)=\frac{R_B'}{1+j\omega R_B'C_B'}.
$$

Its real part is

$$
\operatorname{Re}(Z_B')=
\frac{R_B'}{1+(\omega R_B'C_B')^2}.
$$

The characteristic transition frequency is

$$
f_B=\frac{1}{2\pi R_B'C_B'}.
$$

Below this scale, the barrier contributes appreciable resistance. At higher frequencies, the capacitive branch reduces its real impedance. Whether a negative extracted $R_c$ remains visible depends on the competition between this positive barrier contribution and the bulk-field redistribution.

This is an effective interface model; it does not calculate microscopic injection processes such as tunneling or thermionic emission.

## Edge contacts and vertical contacts are different field problems

For vertical contacts, current must enter the lower layer and redistribute along the channel. The study uses frequency-domain finite-element simulations and a channel-bulk reference,

$$
R_c=R_{\mathrm{connected}}-R_{\mathrm{bulk,B}},
$$

with the channel reference length chosen consistently with that geometry. This differs from the two-bulk subtraction for the edge contact, so the two numerical values of $R_c$ should not be directly compared without their definitions.

The vertical Al–ZnO example predicts a substantial reduction toward low contact resistance in the high-frequency regime. This connects directly to the earlier DC investigations of spreading resistance and current crowding [2–4], where the device geometry and anisotropic transport already play a central role.

## Implications for contact design

A useful modeling workflow is to evaluate bulk and connected structures under consistent excitation, inspect the spatial current distribution, and vary the material response, film thickness, and interface impedance independently. For an experiment, the contact extraction convention and reference geometry should be reported along with the measured frequency-dependent impedance.

The new AC work is a theoretical and computational study. Direct THz experimental validation, microscopic barrier transport, and a full anisotropic AC field solution remain important next steps. Together, these studies provide a path from DC current-crowding models to electromagnetic contact engineering for high-frequency thin-film electronics.

## Read the original research

- [Full arXiv article with supplementary material](https://arxiv.org/html/2612.32468v1) | [PDF](https://arxiv.org/pdf/2612.32468v1)
- [Earlier research post: Exact Spreading Resistance in Vertical Contacts to Anisotropic Thin Films](/articles/exact-spreading-resistance-2d/)
- [Earlier research post: Analytical Theory vs FEM for Anisotropic Vertical Contacts](/articles/analytical-vs-fem-anisotropic-contacts/)

## References

1. M. A. Faisal, Chun Yun Kee, Peng Zhang, and L. K. Ang, “AC Contact Resistance of Metal-Semiconductor Interface at THz Frequency for Thin-Film Transistors,” arXiv:2612.32468v1 (2026), accepted by *Applied Physics Reviews*. [arXiv record](https://arxiv.org/abs/2612.32468v1).
2. M. A. Faisal and P. Zhang, “Impact of Anisotropic Conductivity on Current Crowding and Spreading Resistance in Vertical Contacts to 2D Thin Films,” *ACS Applied Electronic Materials*, vol. 8, pp. 854–864, 2026. [doi:10.1021/acsaelm.5c02130](https://doi.org/10.1021/acsaelm.5c02130) | [Google Scholar record](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=Q94cxr4AAAAJ&citation_for_view=Q94cxr4AAAAJ:hqOjcs7Dif8C).
3. M. A. Faisal and P. Zhang, “Exact field Solution of Contact Resistance in Anisotropic 2D Transistors with Experimental Benchmarking,” *2026 Device Research Conference (DRC)*, pp. 1–2, 2026. [doi:10.1109/DRC69467.2026.11779869](https://doi.org/10.1109/DRC69467.2026.11779869) | [Google Scholar record](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=Q94cxr4AAAAJ&citation_for_view=Q94cxr4AAAAJ:Zph67rFs4hoC).
4. M. A. Faisal and P. Zhang, “Anisotropic Charge Transport and Current Crowding in Vertical Thin-Film Contacts with 2D Layered Materials,” *16th MIPSE Graduate Student Symposium*, 2025. [Symposium abstract booklet](https://mipse.umich.edu/files/16th_Graduate_Symposium_Booklet_v05.pdf#page=27) | [Google Scholar record](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=Q94cxr4AAAAJ&citation_for_view=Q94cxr4AAAAJ:UebtZRa9Y70C).
