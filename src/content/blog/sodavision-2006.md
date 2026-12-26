---
title: "SodaVision (UCSD Chez Bob, 2006)"
subtitle: "Face recognition for 'the most over-designed soda machine in the world' — restored from UCSD archives & CSE 262 paper"
description: "Restored 2006 UCSD SodaVision project page and CSE 262 paper: Star Trek LCARS face-recognition login running on an old car computer inside Chez Bob's soda machine with a 7ms ANN kd-tree and 16-frame election."
pubDate: 2006-06-08
category: "Archive"
tags: ["Archive", "2006", "UCSD", "Computer Vision", "Chez Bob"]
featured: false
---

*Restored from my 2006 UCSD website (`soda/index.html`), architecture chart ([`DivisionOfLabor.pdf`](/downloads/DivisionOfLabor.pdf)), and CSE 262 Spring 2006 paper with Omid Khalili ([`DataOfSodaVision.pdf`](/downloads/DataOfSodaVision.pdf)).*

<figure>
  <img src="/images/archive/soda/SodaVisionTitle.gif" alt="Original 2006 SodaVision pixel header graphic" style="max-width: 360px;" />
</figure>

> **Original 2006 description:**  
> *SodaVision is the subgroup of UCSD Soda Development which focuses on face recognition. SodaVision has nothing to do with the non-vision aspects of the machine outside of interfacing with them.*

In Summer 2006, Chez Bob's custom vending machine at UCSD CSE sparked a mini-wave of tech press — CNET, Slashdot, NetworkWorld, ScienceBlogs, and even a segment on the **Discovery Channel** calling it *"the most over-designed soda machine in the world."* After trying a thumbprint reader and deciding we weren't satisfied, our computer vision subgroup built a live Star Trek LCARS face-recognition login so regulars could simply walk up to the soda machine and get recognized automatically.

<figure>
  <img src="/images/archive/soda/TomScreenShot.jpg" alt="Original 2006 SodaVision Star Trek LCARS face-recognition UI logging in Tom Duerig" />
  <figcaption>Tom winning the 16-frame face-recognition election (blue bar reaching majority → <code>Successful Login FOR: Tom</code>).</figcaption>
</figure>

<figure>
  <img src="/images/archive/soda/OmidScreenShot.jpg" alt="Original 2006 SodaVision Star Trek LCARS UI recognizing Omid Khalili" />
  <figcaption>Omid Khalili's LCARS recognition screen (red bar approaching the election threshold).</figcaption>
</figure>

## Inside the Machine (From *The Data Behind SodaVision*, CSE 262, June 8, 2006)

- **Hardware**: An **old car computer** (Intel Celeron 2 GHz, 512 MB RAM) tucked straight inside the soda machine, fed by a low-quality mounted camera.
- **Vision Pipeline**: OpenCV Viola-Jones face detection → eye localization &amp; pose-regularizing warp → PCA Eigenface projection (storing up to 128 images per user) → hybrid nearest-neighbor + kNN verification → **16-frame temporal boosting election** displayed as the live bar graph on the LCARS UI.
- **Fast Facial Lookup ("The Gray Matter")**: To keep lookups real-time across a 6,400-face repository (50 users × 128 faces), Omid Khalili and I benchmarked linear scan vs. ANN `kd-tree` vs. `bd-tree` vs. `X-tree`:
  - **ANN `kd-tree`**: ~140 ms build time and **7 ms average lookup** — a **17× speedup** for nearest neighbor (and **22×** for kNN) over linear scan, shrinking lookup to just 1/10th of total frame time.
  - **`bd-tree`**: Segfaulted past ~1,500 records.
  - **`X-tree`**: Abandoned after hacking the makefile to compile and hitting integer-overflow segfaults — *"however German comments and variable names made it futile to continue."*

<figure>
  <img src="/images/archive/soda/eyeDetection.jpg" alt="SodaVision prewarp eye detection and postwarp regularized face alignment grid" />
  <figcaption>Eye detection (<code>prewarp!</code>) and regularized face alignment (<code>postwarp!</code>) for Eigenface comparison.</figcaption>
</figure>

## Architecture &amp; Division of Labor

<figure>
  <img src="/images/archive/soda/DivisionOfLabor.jpg" alt="SodaVision Division of Labor architecture diagram: Team Overlord, Team Elephant, Dark Matter, Pink Bloated Skeleton Crew, Team Elite Hacker" />
  <figcaption>Original 2006 architecture diagram (<a href="/downloads/DivisionOfLabor.pdf">download PDF</a>) — featuring Team Overlord, Team Elephant, Dark Matter, Pink Bloated Skeleton Crew, and Team Elite Hacker.</figcaption>
</figure>

### Original 2006 Contributors &amp; Advisors

| Role | Team |
| :--- | :--- |
| **Lead** | Tom Duerig |
| **Data Analysis** | Paul Ruvolo, Adam Bickett |
| **Persistent Storage** | Cynthia Taylor |
| **Resident Storage** | Omid Khalili |
| **Preprocessing** | Robin Hewitt |
| **General Duties** | Iman Mostafavi |
| **Advisors** | Prof. David Kriegman, Prof. Scott Baden |

Read more on the [Chez Bob History page](https://chezbob.ucsd.edu/history.html), download our full [CSE 262 Paper (`DataOfSodaVision.pdf`)](/downloads/DataOfSodaVision.pdf), or see my follow-up UCSD vision library, [SMORs (2007)](/blog/smors-2007).
