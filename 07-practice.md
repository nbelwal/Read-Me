# Practice, answers and exam revision

[Contents](README.md) | [Previous: learning and classification](06-learning-classification.md)

Try the problems before reading the worked answers. Unless a question states otherwise, use uncompressed pixel data without headers or padding; use 1 KiB = 1,024 bytes. The following are practice questions based on the paper themes, not predicted exam questions.

## Questions

1. **Sampling:** Explain sampling and quantization, then find the number of levels in a 4-bit grayscale representation.
2. **Storage:** Find the uncompressed pixel-data size of an 8-bit grayscale image of 600 × 400 pixels, in bytes and KiB.
3. **Aspect ratio:** An 8-bit grayscale image has a width:height ratio of 3:1 and 480,000 pixels. Find dimensions and size.
4. **Histogram:** For `[0,1,1,2; 0,0,2,3]`, list counts and normalized counts at levels 0–3.
5. **Filtering:** Find mean and median of `[2,3,4; 3,20,5; 4,5,8]`.
6. **Orthogonal transform:** With `A=(1/√2)[[1,1],[1,-1]]` and `f=[[1,3],[5,7]]`, compute `A f Aᵀ`.
7. **DFT:** Find the 2-D DFT of `[[1,1],[1,1]]` using the unnormalized forward convention.
8. **Haar:** Compute the normalized 2-D order-2 Haar transform of `[[1,2],[3,4]]`.
9. **Stereo:** A rectified pair has focal length 800 px, baseline 0.1 m and disparity 40 px. Find depth.
10. **Bayes:** 60% of animals are cats. Half the cats and one-quarter of the dogs have pointed ears. Find `P(cat|pointed ears)`.
11. **Clustering:** Cluster `1,2,8,9` with K=2, starting centres 1 and 8. Give the new centres and final clusters.
12. **Linkage:** Find single-link and complete-link distance between `{1,2}` and `{8,9}`.

## Worked answers

1. Sampling discretizes position; quantization maps intensity to discrete levels. `2⁴=16` levels, numbered 0–15.
2. `600×400×8/8 = 240,000 bytes`; `240,000/1,024 = 234.375 KiB`.
3. Let dimensions be `3x` and `x`: `3x²=480,000`, so `x=400`. Dimensions 1,200 × 400; 480,000 bytes or 468.75 KiB.
4. Counts `3,2,2,1`; normalized counts `3/8,2/8,2/8,1/8`. Counts total 8; probabilities total 1.
5. Sum 54, so mean 6. Sorted values are `2,3,3,4,4,5,5,8,20`; median 4.
6. `Af=(1/√2)[[6,10],[-4,-4]]`; `AfAᵀ=[[8,-2],[-4,0]]`.
7. `W=[[1,1],[1,-1]]`; `W f Wᵀ = [[4,0],[0,0]]`. DC equals the sum of the pixels.
8. With `H=(1/√2)[[1,1],[1,-1]]`, `HfHᵀ=[[5,-1],[-2,0]]`.
9. `Z=fB/d = 800×0.1/40 = 2 m`.
10. `P(ears)=0.5×0.6+0.25×0.4=0.4`; `P(cat|ears)=0.3/0.4=0.75`.
11. Assign `{1,2}` and `{8,9}`. Means 1.5 and 8.5; reassignment leaves groups unchanged.
12. Single link `min |a-b|=|2-8|=6`; complete link `max |a-b|=|1-9|=8`.

## Longer-answer practice

1. Explain image acquisition and compare optical, analog and digital image processing. Include one example of each.
2. Explain the DFT and at least four properties; explain why image filtering can be done in the frequency domain.
3. Compare wavelet and Fourier transforms, and continuous and discrete wavelet transforms.
4. Draw the degradation model; compare inverse and Wiener filters, including noise limitations.
5. Explain a pinhole camera, perspective projection, calibration and homography.
6. Compare monocular and stereo depth estimation; discuss disparity, calibration and occlusion.
7. Explain optical flow and the assumptions and steps of Lucas–Kanade.
8. Explain image segmentation, edge detectors and region growing; discuss two applications and two challenges.
9. Compare supervised and unsupervised learning and explain K-means with an example.
10. Define feature vector, feature space, decision region, boundary, linear discriminant and hyperplane.

## Compact formula sheet

- Number of levels: `L=2^b`; data bits: `width×height×bits/pixel`.
- Normalized histogram: `p(r_k)=n_k/N`; equalization: common rule `s_k=round((L-1)CDF(r_k))`.
- Orthogonal: `AᵀA=I`, `A⁻¹=Aᵀ`; unitary: `UᴴU=I`.
- 2-D real orthogonal transform: `F=AfAᵀ`; inverse `f=AᵀFA`.
- 1-D DFT: `F(u)=Σ f(x)e^(-j2πux/N)`; inverse has `1/N` with positive exponent.
- Degradation: `g=h*f+η`; inverse `F̂=G/H` where valid.
- Stereo: `Z=fB/d` for rectified geometry and consistent units.
- Flow: `I_xu+I_yv+I_t=0` under small-motion brightness constancy.
- Bayes: `P(C|X)=P(X|C)P(C)/P(X)`.
- Euclidean distance: `√Σ(xᵢ-yᵢ)²`; linear boundary: `wᵀx+w₀=0`.

## Revision checklist

- [ ] I can explain sampling, quantization, resolution and storage units.
- [ ] I can calculate a histogram and explain equalization without claiming it is always perfectly flat.
- [ ] I can compare mean, median and Laplacian filters and describe frequency-domain filters.
- [ ] I can work through 2 × 2 orthogonal, DFT, DCT and Haar examples using the given convention.
- [ ] I can explain degradation, noise and inverse/Wiener filtering.
- [ ] I can compare RGB, CMYK and HSI.
- [ ] I can explain projection, calibration, homography, stereo and optical flow.
- [ ] I can compare edge and region segmentation.
- [ ] I can explain Bayes classification, discriminants, K-means and hierarchical clustering.
- [ ] I can write concise 5-, 8- and 10-mark answers and show the steps in numericals.
