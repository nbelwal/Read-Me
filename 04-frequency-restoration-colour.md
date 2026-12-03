# Frequency filtering, restoration and colour

[Contents](README.md) | [Previous: transforms](03-transforms.md) | [Next: computer vision](05-computer-vision.md)

## 1. Frequency-domain filtering

Slow changes in intensity are associated with low spatial frequencies; sharp changes, edges, fine detail and some noise contribute higher frequencies. Frequency filtering transforms an image, multiplies its frequency coefficients by a filter response, and transforms back.

Typical steps: pad as appropriate; transform the image using the DFT; shift the zero-frequency component to the centre for convenient filter design/visualization; multiply by `H(u,v)`; undo the shift; inverse transform; crop and take the real result as appropriate. Centering reorganizes the spectrum for convenience, not a change to the underlying information.

**Low-pass filters** suppress higher frequencies and smooth images; **high-pass filters** suppress lower frequencies and emphasize detail and edges but may amplify noise. Band-pass filters retain a chosen frequency band; band-reject filters suppress one.

Let `D` be distance from the frequency origin and `D0` the cutoff:

| Low-pass filter          | Transfer function                 | Effect                                       |
| ------------------------ | --------------------------------- | -------------------------------------------- |
| Ideal                    | `H=1` for `D≤D0`, else `0` | Abrupt cutoff; may cause ringing near edges  |
| Butterworth, order `n` | `H=1/[1+(D/D0)^(2n)]`           | Smoother transition; higher order is sharper |
| Gaussian                 | `H=exp[-D²/(2D0²)]`           | Smooth transition, generally less ringing    |

Corresponding high-pass filters can be formed by `1-H_LP`. An ideal filter's sharp frequency cutoff has a spatial response that can cause ringing; it is not automatically the best choice.

## 2. Degradation and restoration

Degradation is unwanted image quality loss caused by motion blur, defocus, atmospheric effects, sensor noise or other processes. A standard linear, space-invariant model is:

`g(x,y) = h(x,y) * f(x,y) + η(x,y)`
`G(u,v) = H(u,v)F(u,v) + N(u,v)`

Here `f` is the original, `h` the blur/degradation function, `η` noise and `g` the observed image; `*` means convolution. The simple frequency product assumes an appropriate convolution/boundary model.

**Enhancement** aims to make an image more useful or visually clear; **restoration** estimates an original image using a model of degradation and noise. An enhancement can be subjective; restoration uses assumptions about the imaging process.

### Noise models

- **Gaussian:** noise values follow a normal distribution, specified by mean and variance; models some sensor/electronic noise.
- **Salt-and-pepper (impulse):** isolated bright and dark pixels; median filtering often helps.
- **Rayleigh:** a skewed probability distribution with one-sided support, parameterized according to the chosen formula.
- **Gamma/Erlang:** a positive-support distribution; useful in some imaging noise models.

Noise is a random process; its distribution describes probabilities, not the spatial appearance of every particular image. Choose a filter based on the model and the cost of losing detail.

### Inverse and Wiener filtering

Ignoring noise and where `H≠0`, inverse filtering estimates `F̂=G/H`. It can fail where `H=0` and amplify noise where `H` is small. The degradation function must also be known or estimated.

The Wiener filter is a minimum mean square error (MMSE) estimator under its model. In a common frequency-domain form:

`F̂ = [H* / (|H|² + Sη/Sf)] G`

`H*` is the complex conjugate, and `Sη` and `Sf` are noise and original-image power spectra. This balances reversal of blur with noise amplification. In practice the spectra are estimated or approximated; results depend on their accuracy. If noise is negligible and `H` is nonzero, it approaches inverse filtering. When noise is substantial, it suppresses unstable components more strongly. MMSE does not guarantee a visually perfect reconstruction.

## 3. Colour models

### RGB

RGB is additive light: red, green and blue components combine on screens. For 8-bit channels, black is `(0,0,0)`, white `(255,255,255)`, yellow `(255,255,0)`, cyan `(0,255,255)` and magenta `(255,0,255)`. Equal R, G and B give a neutral gray. An uncompressed 8-bit-per-channel RGB image uses 24 bits/pixel, excluding metadata/padding.

### CMY and CMYK

CMY is subtractive: inks absorb parts of incoming light. For normalized values, `C=1-R`, `M=1-G`, `Y=1-B` in the ideal model. CMYK adds black ink (`K`) for practical printing: real inks are imperfect, and separate black supports dark tones and clear text. Real colour conversion also depends on device and colour profiles.

### HSI

**Hue** identifies the colour family, **saturation** describes its purity or vividness, and **intensity** describes brightness in the model. HSI separates an intensity component from colour information, useful for some enhancement operations. In the standard HSI model, `I=(R+G+B)/3` for normalized RGB. Do not confuse HSI with HSV or HSL: their brightness/lightness definitions differ.

### Colour properties

Brightness concerns perceived lightness; contrast concerns differences between regions. Hue and saturation describe chromatic attributes; chromaticity describes colour independently of overall intensity within a chosen colour representation.

## Exam practice

- Compare low- and high-pass filters; list ideal, Butterworth and Gaussian examples (December 2025).
- Draw the degradation model, explain inverse filtering and discuss Wiener filtering (June 2024, June 2026).
- Compare RGB, CMY and CMYK; explain hue and saturation (December 2023, June 2026).

## 4. Frequency filters: a closer look

Suppose an image contains a smooth sky, a sharp building edge and random speckle. The smooth sky contributes mainly slow spatial variation; the edge contains fast variation; speckle can also contain fast variation. Therefore a low-pass filter can reduce some high-frequency noise but may blur the building edge. A high-pass filter can emphasize the edge but also emphasize the speckle. Frequency is a description of variation, so neither category corresponds exclusively to “useful” or “unwanted.”

### Why centre the spectrum?

In the conventional unshifted DFT array, zero frequency is at the origin, normally a corner of the displayed array. Reordering the coefficients moves it to the centre, making radial filters easy to visualize and construct. The reordering is undone before inverse transformation. For appropriately sized images, multiplying by `(-1)^(x+y)` before the DFT is one traditional way to perform the corresponding centering operation; explicit frequency-array shifting is another implementation approach.

### Choosing an ideal, Butterworth or Gaussian filter

An ideal low-pass filter makes a hard decision at its cutoff: pass everything inside, block everything outside. Its abrupt transition can lead to ringing near sharp spatial boundaries. A Butterworth filter transitions smoothly, with order controlling steepness. A Gaussian transitions smoothly without a sharp cutoff and often gives gentler results. A smaller cutoff generally removes more high-frequency detail. Use the formula and state the definition of cutoff used in the question.

## 5. Image degradation and restoration: exam explanation

Picture a moving camera taking a photograph. The scene is `f`; motion introduces blur modelled by `h`; sensor effects add noise `η`; the saved image is `g`. The model `g=h*f+η` is a simplification that is useful when blur can be represented as a linear, shift-invariant convolution and noise is additive.

For an 8–10 mark answer: define degradation, draw `f → blur h → add noise η → g`, write the equation, define every symbol, give an example and explain the restoration goal. Do not imply every real image degradation obeys this simple model.

**Inverse filtering:** in a noise-free model, `G=HF`, so divide by `H` to estimate F. If H is zero, information at that frequency cannot be recovered by division; when H is tiny, even small noise can be magnified. A wrong estimate of H also produces errors.

**Wiener filtering:** choose an estimate that minimizes expected squared error under the assumed image/noise statistics. When noise is small relative to the signal, the filter can attempt more aggressive inversion; where noise is high or blur suppresses a frequency, it places less trust in inversion. It needs known or estimated spectra, so its success depends on its assumptions.

## 6. Noise models in exam answers

Gaussian noise is often described by its mean and variance: the mean controls its centre, variance its spread. Salt-and-pepper noise contains extreme isolated values; a median filter is often effective. Rayleigh and gamma are other probability distributions used in models, with specific formula conventions and parameters supplied by the course or question. Noise distribution alone does not specify every spatial property, such as whether neighbouring noise samples are correlated.

If asked to discuss a model, state the name, distribution, effect and one possible treatment. A filter is not a universal cure: stronger smoothing can remove useful details.

## 7. Colour models: worked examples and exam answer

### RGB mixing

RGB is additive light. With values normalized to 0–1, red `(1,0,0)` plus green `(0,1,0)` gives yellow `(1,1,0)` in the ideal additive model. Equal components produce neutral grays: `(0,0,0)` black, `(0.5,0.5,0.5)` mid-gray and `(1,1,1)` white. In an 8-bit channel, these correspond approximately to 0, 128 and 255.

If red and blue are at 0.5 and green is at 1, the colour is a **light, partially desaturated green** in an ideal RGB representation: green is strongest while the equal red and blue components add a neutral contribution. Actual appearance depends on display and viewing conditions. This addresses the style of question in the December 2024 paper.

### CMY and CMYK

With normalized RGB red `(1,0,0)`, ideal CMY is `(1-1,1-0,1-0)=(0,1,1)`: magenta plus yellow produces red in the ideal subtractive model. Separate black ink in CMYK helps with dark areas and text; practical device conversion is more complex than this ideal complement equation.

### HSI and colour attributes

Hue answers “which colour family?”; saturation answers “how vivid or pure?”; intensity represents the model's brightness component. For normalized red `(1,0,0)`, standard HSI intensity is `(1+0+0)/3=1/3`. A desaturated red is less vivid, while reducing intensity makes it darker. HSI differs from HSV and HSL, so use the correct model definition.

**Five-mark RGB answer:** define additive colour and the three channels, explain black and white combinations, give two mixed-colour examples, and mention displays. **Five-mark HSI answer:** define each component, give a practical example, and explain why separating intensity can be useful.
