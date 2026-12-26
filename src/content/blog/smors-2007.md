---
title: "SMORs: Scalable Multimodal Object Recognition (UCSD, 2007)"
subtitle: "A cascade of SUGARs (Simple Unimodal General Abstract Recognizers) — rotation-invariant object detection trained in under 10 seconds"
description: "Restored from Tom Duerig's 2007 UCSD website and research poster: SMORs (Scalable Multimodal Object Recognition) C++ LGPL library, SUGARs cascades, GroZi-120 grocery detection, license plate detection, and <10s training vs. Viola-Jones."
pubDate: 2007-03-19
category: "Archive"
tags: ["Archive", "2007", "UCSD", "Computer Vision", "SMORs", "GroZi"]
featured: false
---

*Restored from my March 2007 UCSD SMORs website (`overview.html`, `SMORwebTitle.jpg`) and research poster ([Download original `SMORs_poster.pdf`](/downloads/SMORs_poster.pdf)).*

<figure>
  <img src="/images/archive/smors/SMORwebTitle.jpg" alt="Original 2007 SMORs (Scalable Multimodal Object Recognition) website banner" />
</figure>

## Original 2007 Overview (Verbatim)

> SMORs is a c++ library (LGPL) for detecting objects. A given SMOR (Scalable Multimodal Object Recognizer) is composed of a cascade of SUGARs (Simple Unimodal General Abstract Recognizers).
>
> Each SUGAR has the mandate that it is not allowed to get lower than the minimum specified hit rate. Other than that there are no restrictions on what a SUGAR can be.
>
> By not restricting the 'intelligence' of a SUGAR, it is possible to have very stupid fast SUGAR's eliminate the majority of canidate regions before turnning to expensive modern SUGAR's to distinguish between the more difficult cases. As an example, if you can eliminate 90% of potential regions with hue, you can afford to compare the remaining 10% of regions versus a collection of templates while maintaining realtime performance.
>
> Though in theory SUGAR's should be advanced object detection/recognition components like SIFT, Viola Jones, MSERs, at the time of this writing none are what would be considered modern. Simple metrics like color histograms, feature points with SSD descriptors, and PCA are some of the more modern SUGARs. The simplest SUGARs are things like raw SSD and mean multiscale derivative per region.
>
> Currently there is no public package which contains an executable. The newest source however is available on sourceforge via svn under the project name `smors`.

## The SUGARs Cascade

A degenerate SMOR can contain a single SUGAR, or stack up to 8 progressively richer recognizers:

- **Sobelity** — Multiscale measure of lines/area (`SobelMean`)
- **Laplacity** — Multiscale measure of corners/area (`LaplaceMean`)
- **Histograms** — Hue, Saturation, Intensity, Laplacity, Sobelity, and gradient-angle histograms
- **Gabor Jets** — Rotation-invariant Gabor responses (`GaborHist`)
- **PCA (Eigen-Objects)** — Distance to object subspace plus nearest-neighbor distance within subspace
- **Fudge (*Features of Unknown Depth Governed by Epipoles*)** — Finds, describes, and matches local features under planar or simple perspective assumptions, then counts inliers

## Research Poster & Benchmark vs. Viola-Jones

Tweaked for comparable runtime (~9–10 runs/second) as a rotation-invariant alternative to Viola-Jones:

| Metric | SMORs | Viola-Jones |
| :--- | :---: | :---: |
| **Training Time** | **&lt; 10 sec** | 4–48 hours |
| **True Positives (TP)** | **0.94** (64 found) | 0.64 (44 found) |
| **False Positives (FP)** | 18 | 4 |
| **Speed (runs/sec)** | 9.12 | 9.99 |

<figure>
  <img src="/images/archive/smors/SMORs_poster.jpg" alt="Original 2007 UCSD SMORs research poster with real s'mores photos, SUGARs cascade, GroZi-120 shelf detection, and Viola-Jones benchmark" />
  <figcaption>Original 2007 UCSD research poster (<a href="/downloads/SMORs_poster.pdf">download full PDF</a>). Many thanks to Robin Hewitt, Serge Belongie, Stephan Steinbach, Carolina Galleguillos, and Michele Merler.</figcaption>
</figure>

## Live Detections: GroZi-120, Faces, Kittens &amp; License Plates

<figure>
  <img src="/images/archive/smors/SMORonReNu.jpg" alt="Six-stage SMORs SUGAR cascade narrowing down ReNu bottles on a Sunshine Store grocery shelf for GroZi-120" />
  <figcaption><strong>GroZi-120 (Sunshine Store):</strong> Six-stage cascade (<code>SobelMean → LaplaceMean → Intensity → Hue → Gradient Angle → Live</code>) homing in on ReNu bottles for grocery assistance for the visually impaired.</figcaption>
</figure>

<figure>
  <img src="/images/archive/smors/SMORFace.jpg" alt="SMORs.exe running myFirstSMOR.xml detecting Tom Duerig's face in Windows XP" />
  <figcaption><code>myFirstSMOR.xml</code> pruning 259,448 negative windows down to 122,379 (Sobel) → 18,460 (ColorHist) → 2,037 (GaborHist) → final face box.</figcaption>
</figure>

<figure>
  <img src="/images/archive/smors/SMORCat.jpg" alt="SMORs.exe running kittenSMOR2.xml detecting a kitten peeking out of a blue blanket" />
  <figcaption><code>kittenSMOR2.xml</code> cascading 554,843 windows → 337,777 → 1,578 → 120 detections on a kitten peeking out of a blanket.</figcaption>
</figure>

<figure>
  <img src="/images/archive/smors/LPD2.jpg" alt="SMORs license plate detection across four parking lot cars" />
  <figcaption>License Plate Detection (LPD) using <code>LaplaceMean</code> cascades across parking-lot vehicles.</figcaption>
</figure>
