# Image transforms: orthogonal, DFT, DCT and wavelets

[Contents](README.md) | [Previous: spatial enhancement](02-spatial-enhancement.md) | [Next: frequency, restoration and colour](04-frequency-restoration-colour.md)

## 1. Why transform an image?

A transform expresses the same image in another set of components. Frequency representations can make filtering easier; DCT coefficients can concentrate energy for compression; wavelets describe details at multiple scales. Invertible transforms preserve information when all coefficients are retained, although rounding, filtering or compression can discard it.

## 2. Orthogonal and unitary matrices

A real square matrix `A` is **orthogonal** if `AᵀA = I`; then `A⁻¹ = Aᵀ`. Its rows and columns are orthonormal. A complex square matrix `U` is **unitary** if `UᴴU = I`, where `ᴴ` is conjugate transpose; hence `U⁻¹ = Uᴴ`. A real orthogonal matrix is a special case of a unitary matrix.

These transformations preserve inner products and vector lengths: `(Ux)ᴴ(Uy) = xᴴy`, so `||Ux||² = ||x||²`. For a square matrix, if `AᵀA = I`, then `Aᵀ` is its inverse; conversely `A⁻¹ = Aᵀ` implies `AᵀA = I`.

For a real orthogonal transform of image matrix `f`, one convention is `F = A f Aᵀ` and inverse `f = Aᵀ F A`. For a unitary matrix use `F = U f Uᴴ`, inverse `f = Uᴴ F U`. Always check which convention the question gives.

### Worked 2 × 2 example

Let `A = (1/√2)[[1,1],[1,-1]]` and `f = [[1,3],[5,7]]`. The rows of A have length 1 and zero dot product, so A is orthogonal.

`A f = (1/√2)[[6,10],[-4,-4]]` and `F = A f Aᵀ = (1/2)[[16,-4],[-8,0]] = [[8,-2],[-4,0]]`.

Since `Aᵀ = A` here, `Aᵀ F A = [[1,3],[5,7]]`. The result relies on the normalized `1/√2`; use the exact matrix printed in the exam.

## 3. Discrete Fourier transform (DFT)

For a length-N sequence, with unnormalized forward convention:

`F(u) = Σ[x=0…N-1] f(x) exp(-j 2πux/N)`; inverse `f(x) = (1/N) Σ[u=0…N-1] F(u) exp(+j 2πux/N)`.

The 2-D DFT applies the same idea in both dimensions; for an M × N image its inverse has factor `1/(MN)` under this convention. Properties include linearity, separability, periodicity, invertibility, and the relationship between spatial convolution and frequency multiplication. The DFT coefficients can be complex; magnitude indicates component strength and phase contains positional/structural information.

**1-D example from June 2024:** `f=[1,0,-1,0]`. Substitution yields `F=[0,2,0,2]`. The zero-frequency term is the sum, 0.

**2 × 2 example:** let `W=[[1,1],[1,-1]]`. With this unnormalized forward convention, `F=W f Wᵀ`; the inverse has factor 1/4. For `f=[[1,1],[1,1]]`, `F=[[4,0],[0,0]]`. For `f=[[1,2],[3,4]]`, `F=[[10,-2],[-4,0]]`. The DC coefficient equals the sum of input pixels.

## 4. Discrete cosine transform (DCT)

The DCT represents data using cosine basis functions. It has real coefficients and often concentrates image energy in a small number of coefficients, useful for lossy compression such as JPEG. Retaining fewer coefficients can discard detail; the DCT itself is invertible if all coefficients are retained.

For the orthonormal DCT-II of order 2, `C=(1/√2)[[1,1],[1,-1]]`, and the two-dimensional transform is `F=C f Cᵀ`; inverse is `f=Cᵀ F C`. For `f=[[1,2],[3,4]]`, `F=[[5,-1],[-2,0]]`. At order 2 the orthonormal DCT and Haar matrices happen to coincide; they differ in general. Normalization conventions matter.

## 5. Wavelets and Haar

A wavelet is a localized wave-like function used at different scales and positions. A standard continuous mother wavelet has finite energy and zero integral. Scaling changes the range of detail; shifting changes location. A sine wave extends periodically, while a wavelet is localized. Wavelet transforms provide multiscale and location information; the ordinary Fourier transform describes global frequency components without directly locating changes.

**CWT** uses continuously varying scales and shifts in its mathematical formulation; **DWT** uses selected discrete scales and shifts and can give a compact representation for digital processing. Uses include compression, denoising and feature extraction.

The normalized order-2 Haar matrix is `H=(1/√2)[[1,1],[1,-1]]`. It forms an average-like coefficient and a difference-like coefficient. For `f=[[1,2],[3,4]]`, `H f Hᵀ = [[5,-1],[-2,0]]`. For the pair `[4,8]`, the normalized coefficients are `12/√2` and `-4/√2`.

DFT uses complex exponentials and is useful for frequency filtering; DCT uses cosine components and often concentrates energy; wavelets describe local information at multiple scales. No one transform is always best: the task and data matter.

## Exam practice

- Compare orthogonal and unitary transforms and explain inner-product preservation (December 2023, June 2025).
- Calculate the order-2 DCT matrix (June 2023, December 2024).
- Explain wavelet properties; compare DWT/CWT and wavelet/Fourier transforms (June 2023, December 2023, June 2026).
- Compute a small DFT or Haar transform, explicitly stating the normalization used.

## 6. Building intuition: what a transform does

Think of describing a musical chord either as a changing waveform or as the notes making it up. An image transform similarly represents pixel values in terms of basis patterns. Some basis patterns describe broad changes; others describe finer changes. The transform itself does not have to remove information: filtering or discarding coefficients afterward is what changes the representation.

For an invertible transform, there are two directions: **forward** converts pixels to coefficients, and **inverse** converts coefficients back. In an exam, write the convention used, because a factor may be placed in the forward transform, the inverse, or shared between them.

## 7. Orthogonal and unitary transforms in detail

An orthogonal matrix has rows (and columns) that are mutually perpendicular and each have length one. For `A=(1/√2)[[1,1],[1,-1]]`, the row dot product is `(1×1+1×(-1))/2=0`; each squared row length is `(1²+1²)/2=1`. Thus `AᵀA=I`. To undo `A`, multiply by `Aᵀ`.

For complex data, transpose alone is not enough: take the complex conjugate as well. This produces the **conjugate transpose** `Uᴴ`. If `UᴴU=I`, U is unitary. Inner products and lengths are preserved, so a unitary transform changes coordinates without changing total squared magnitude. A real orthogonal matrix is therefore a unitary matrix whose entries are real.

### Complete forward and inverse example

Take `f=[[1,3],[5,7]]` and `A=(1/√2)[[1,1],[1,-1]]`.

1. Left multiplication gives `Af=(1/√2)[[6,10],[-4,-4]]`.
2. Multiply by `Aᵀ`: `F=(1/2)[[6,10],[-4,-4]][[1,1],[1,-1]]`.
3. Thus `F=(1/2)[[16,-4],[-8,0]]=[[8,-2],[-4,0]]`.
4. To reverse, `AᵀF=(1/√2)[[4,-2],[12,-2]]` and multiplying by `A` yields `[[1,3],[5,7]]`.

For the exam, use the exact transform and scaling provided in the question. Do not assume a printed matrix is normalized simply because it looks similar to this one.

## 8. DFT: from a sequence to frequency coefficients

For an N-point signal, the DFT calculates one coefficient for each discrete frequency index. The coefficient at index 0 is the **DC term**. Under the unnormalized forward convention it is the sum of the input values. Other coefficients describe patterns of change. Coefficients can be complex: magnitude and phase provide different information.

### Worked PYQ: `f=[1,0,-1,0]`

With `N=4`, `F(u)=Σ f(x)e^(-j2πux/4)`. Only x=0 and x=2 contribute, so `F(u)=1-e^(-jπu)`. For u=0,1,2,3, the exponential values are 1,-1,1,-1. Therefore `F=[0,2,0,2]`. The input sum is `1+0-1+0=0`, confirming the DC term.

### Worked 2-D DFT

For `f=[[1,1],[1,1]]` and order-2 matrix `W=[[1,1],[1,-1]]`, `Wf=[[2,2],[0,0]]`. Multiplying by `Wᵀ` gives `F=[[4,0],[0,0]]`. This is a constant image, so there is a DC component and no nonzero-frequency component under this convention. The inverse is `f=(1/4)WᵀFW`. The factor is `1/4` because there are four image samples.

**How to present properties:** define linearity; explain that separability permits row and column transforms; mention periodicity; state that convolution in the appropriate spatial model becomes frequency multiplication; and describe the inverse. Some DFT convolution statements assume circular convolution or suitable padding, an important qualification in implementations.

## 9. DCT and comparison with DFT

The DCT uses cosines and has real-valued coefficients. In many natural-image blocks, much of the energy is concentrated in a smaller number of lower-frequency coefficients. A compression system may quantize or discard small coefficients; that step loses information, not the invertible DCT alone.

For an order-2 orthonormal DCT, `C=(1/√2)[[1,1],[1,-1]]`. With `f=[[1,2],[3,4]]`, first calculate `Cf=(1/√2)[[4,6],[-2,-2]]`. Then `CfCᵀ=(1/2)[[10,-2],[-4,0]]=[[5,-1],[-2,0]]`.

For a comparison answer, distinguish the mathematical basis (complex exponentials versus cosines), coefficient type, energy concentration and applications. Avoid claiming DCT is universally better: DFT is especially useful for frequency analysis and filter design, while DCT is widely used in compression.

## 10. Wavelets and Haar: concept to calculation

A sine wave can repeat indefinitely; a wavelet has localized activity. The mother wavelet is shifted to examine locations and scaled to examine different sizes of detail. Many wavelets have compact support, but not every wavelet does. CWT uses continuously varying scale and shift in its mathematical definition; DWT uses selected discrete values and can provide an efficient digital representation.

At each stage, the Haar transform forms average-like and difference-like values. For inputs 4 and 8, the normalized coefficients are `(4+8)/√2=12/√2` and `(4-8)/√2=-4/√2`. For a 2-D image, transform along both axes. For `[[1,2],[3,4]]`, the result is `[[5,-1],[-2,0]]`, shown in the DCT calculation because the order-2 matrices happen to coincide. The top-left coefficient captures the coarse level; the other coefficients encode directional or diagonal differences under the chosen arrangement.

**Eight-mark outline:** define wavelet, explain scale and shift, give properties (localized, finite energy, zero integral for a standard continuous wavelet), compare with the Fourier representation, then mention applications such as denoising and compression. For CWT vs DWT add the scale/shift and representation comparison.
