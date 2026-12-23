---
title: "Anriku WebGPU Storm Clouds"
description: "A JavaScript library with TypeScript definitions for drawing moving clouds and lightning on a canvas with WebGPU."
category: "frontend"
type: "library"
url: "https://github.com/anriku-ventures/webgpu-storm-clouds"
pricing: "free"
tags:
  - webgpu
  - wgsl
  - typescript
  - animation
  - canvas
status: "published"
dateAdded: "2026-12-23"
---

# Anriku WebGPU Storm Clouds

## Overview

Anriku WebGPU Storm Clouds is a JavaScript library with TypeScript definitions for rendering animated clouds and lightning effects on an HTML canvas using WebGPU. Its interactive demo allows developers to pause the scene, inspect frame timings across calm sky and lightning-strike states, and read the underlying WGSL shaders directly.

## Key Capabilities

- Renders procedural moving clouds and lightning flashes on a `<canvas>` using WebGPU
- Ships with TypeScript definitions for typed frontend integration
- Interactive [live demo](https://anriku-ventures.github.io/webgpu-storm-clouds/) with scene pause controls and WGSL shader inspection
- Displays frame-timing telemetry comparing steady cloud rendering against lightning strikes to guide fallback decisions (such as keeping a static image on constrained devices)

## Useful for

- Adding atmospheric WebGPU canvas backgrounds to landing pages and web experiences
- Studying practical WGSL shader implementations for volumetric-style clouds and lightning
- Benchmarking WebGPU frame timings to gracefully degrade animations on lower-power devices

## Notes

- Licensed under the MIT license.
- Requires a WebGPU-capable browser to run the animation; the WGSL shaders can be read in the demo without WebGPU support.
- Contains lightning flash animations.
