---
layout: post
title: "Deriving a shell model of turbulence  (Part 3)"
permalink: /_posts/2026-01-01-shell-model-of-turbulence3 -
author: Florian Heyder
readtime: 15
tags: [turbulence, fluid dynamics, fluid mechanics, physics, REWA, turbulence model, low order model, waveset approximation, Fourier-Weierstraß series]
thumbnail-img: /assets/img/2026-01-01-shell-model-of-turbulence3/thumbnail.jpg
cover-img: /assets/img/2026-01-01-shell-model-of-turbulence3/cover.jpg
---

### What happened so far
In part [part one]({% post_url 2024-10-20-shell-model-of-turbulence1 %}), we derived the incompressible Navier–Stokes equations in spectral space and showed how the nonlinear term leads to triadic interactions between Fourier modes, providing the foundation for energy transfer across scales. In part [part two]({% post_url 2026-01-01-shell-model-of-turbulence2 %}) , we introduced the Reduced Waveset Approximation (REWA), restricting the infinite set of wavevectors to geometrically scaled shells that retain essential intra- and inter-shell couplings while remaining computationally tractable. We also defined a divergence-free large-scale forcing and clarified how this reduced spectral model represents interactions between eddies of different sizes.


### Introduction
In this third part of the series, we turn to the energy balances between the individual shell levels and present the first numerical simulations of the low-order model, using them to examine which fundamental features of turbulent dynamics this reduced description is able to capture.