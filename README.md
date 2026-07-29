# go-raydiance

**A multithreaded Monte Carlo path tracer in pure Go — global illumination, glossy and glass materials, and a k-d tree, with zero dependencies.**

<p align="center"><img src="pathtracer/spheres.png" width="640" alt="Recursive tree of glossy spheres rendered with global illumination"></p>

go-raydiance renders physically based images by tracing thousands of light paths per pixel. It handles diffuse, specular, glossy, metallic, and transparent (refractive) materials, samples area lights directly for clean shadows, and accelerates ray/scene intersection with a k-d tree — all on Go's standard library alone.

<p align="center">
  <img src="pathtracer/transparent.png" width="300" alt="Blue glass sphere refracting light with a colored caustic">
  <img src="pathtracer/hello.png" width="300" alt="Matte sphere on a plane with a soft shadow">
</p>

## Features
- **Monte Carlo path tracing** with multi-bounce global illumination and gamma-correct output.
- **Rich materials:** diffuse, specular (Fresnel), glossy/rough via cone sampling, metallic, and transparent with index-of-refraction and tinting.
- **Direct light sampling** of spherical emitters using solid-angle importance sampling; optionally sums every light per hit for lower noise.
- **k-d tree acceleration** with median-split partitioning for fast intersection of large scenes.
- **Parallel rendering:** one goroutine per CPU core, stratified anti-aliasing, and a live progress bar with rays/sec and ETA.
- **Depth-of-field camera** (aperture + focal distance) plus variance, standard-deviation, and sample-count output channels.

## Run it
GOPATH-style project (pre-modules Go). From the repo root:
```sh
cd pathtracer
export GOPATH="$PWD"
GO111MODULE=off go install examples
./bin/examples          # writes spheres.png to the current directory
```
`main.go` selects the scene — swap `RenderSpheres()` for `RenderHello()`, `RenderTransparent()`, `RenderFurnace()`, or `RenderBeads()`.

## How it works
Each pixel shoots stratified camera rays; at every surface hit the sampler splits into diffuse and specular bounces, gathers direct light by sampling emitters within their solid angle, and recurses for indirect light up to a bounce limit. Rays traverse a k-d tree built by recursively splitting shapes at the median of the best axis. Per-pixel radiance is accumulated with an online mean/variance estimator, gamma-corrected, and encoded to PNG.

Tech: Go (standard library only). Structured after Michael Fogleman's `pt`, extended with all-light sampling and optimizations.
