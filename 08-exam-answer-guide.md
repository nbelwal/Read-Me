# Exam answer guide: examples you can adapt

[Contents](README.md) | [Practice and answers](07-practice.md)

The answer length and depth should fit the marks and wording of the actual question. The examples below illustrate how to combine a definition, explanation, example, diagram and limitation. Learn the reasoning rather than memorizing wording.

## 1. Explain sampling and quantization with examples

**Model answer:** Image digitization converts a continuous image into a digital representation. It involves sampling, which selects discrete spatial positions, and quantization, which maps measured intensities to a finite number of values.

```text
Continuous image → Sampling → Quantization → Digital image
                    positions   intensity
```

For example, a sampled grid can have 1,200 columns and 400 rows. Each position becomes a pixel. If the intensity at each position is quantized using 8 bits, it can take one of `2⁸=256` levels. Sampling determines spatial resolution; quantization determines intensity resolution. Inadequate spatial sampling can produce aliasing, while too few intensity levels can produce visible bands.

If the question asks for a numerical, add the relevant calculation and state the assumptions, such as bit depth and compression.

## 2. Explain image degradation and restoration

**Model answer:** Image degradation is an unwanted loss of image quality caused by processes such as motion blur, defocus or sensor noise. A common linear model is `g(x,y)=h(x,y)*f(x,y)+η(x,y)`, where f is the original, h is the degradation function, η is additive noise, g is the observed image and `*` is convolution.

```text
Original f → Degradation h → Add noise η → Observed g
```

For example, hand movement during exposure can blur a photograph. Image restoration estimates the original using a model of degradation and noise. Inverse filtering divides by H in the frequency domain under a noise-free assumption, but it is unstable when H is small or zero. Wiener filtering accounts for both degradation and noise using statistical estimates and minimizes mean square error under its assumptions. Its result depends on the accuracy of those estimates.

## 3. Compare low-pass and high-pass filtering

**Model answer:** A low-pass filter retains more low-frequency content and suppresses higher frequencies. It is used for smoothing and can reduce some high-frequency noise, but can also blur edges. A high-pass filter suppresses low-frequency content and retains or emphasizes higher frequencies; it is useful for edge emphasis and sharpening, but can emphasize noise.

Ideal, Butterworth and Gaussian filters are common low-pass designs. An ideal filter has a sharp cutoff that may cause ringing. Butterworth provides a gradual transition controlled by its order; Gaussian provides a smooth transition. A high-pass counterpart can be constructed from `1-H_LP` under the stated normalization.

For a frequency-domain process, show: DFT → optional centering → multiplication by filter response → undo centering → inverse DFT. State that the shift is a rearrangement for convenient processing.

## 4. Explain wavelets and compare them with Fourier transforms

**Model answer:** A wavelet is a localized wave-like function used to analyse a signal at different scales and locations. A standard continuous mother wavelet has finite energy and zero integral. Scaling the wavelet changes the range of detail, and shifting it changes the location being examined.

The ordinary Fourier transform represents the signal using frequency components and is useful for frequency analysis. The wavelet transform provides information at multiple scales and can help locate changes. In the CWT, scale and shift vary continuously in the mathematical formulation; in the DWT, selected discrete scales and shifts are used. Applications include image compression and denoising. The Haar transform is a simple DWT based on average-like and difference-like coefficients.

If a numerical is requested, show the matrix, the selected normalization and each multiplication. See the worked Haar calculation in [transforms](03-transforms.md).

## 5. Compare single-camera and stereo depth estimation

**Model answer:** A camera projects a 3-D scene onto a 2-D image. A single-camera system can use depth cues such as perspective, known object size or motion across frames, but one image can be ambiguous. Stereo vision uses two cameras at different positions. A scene point appears at different positions in the two images; after calibration and rectification, the system finds corresponding points and calculates disparity.

For the standard rectified model, `Z=fB/d`, where Z is depth, f is focal length in pixels, B is the baseline and d is disparity in pixels. A larger baseline can improve depth sensitivity but make matching harder. Camera calibration estimates parameters and relative pose. Stereo challenges include occlusion, textureless surfaces and inaccurate correspondence. Applications include robot navigation and obstacle perception.

## 6. Explain optical flow and Lucas–Kanade

**Model answer:** Optical flow is the apparent movement of brightness patterns between image frames. Under a small-motion brightness-constancy assumption, the optical-flow constraint is `I_xu+I_yv+I_t=0`. Here u and v are horizontal and vertical flow, and the I terms represent spatial and temporal intensity derivatives. One pixel gives one equation for two unknowns.

Lucas–Kanade assumes pixels in a small window move approximately together. It combines their equations and estimates u and v by least squares. It works best for small motions, stable brightness and textured neighbourhoods; occlusion, large motion and uniform areas can cause difficulty. Applications include tracking and video analysis.

## 7. Explain K-means clustering

**Model answer:** K-means is an unsupervised partitioning algorithm that groups points into K clusters, each represented by its mean or centroid. Select K initial centroids, assign points to the nearest one, recompute each centroid from its assigned points, and repeat until a stopping condition is met.

For points `1,2,8,9`, K=2 and initial centroids 1 and 8, the groups are `{1,2}` and `{8,9}`. Their updated centroids are 1.5 and 8.5. The next assignment is unchanged, so stop. The result can depend on K and initialization; outliers can affect means.

## 8. Explain Bayes classification

**Model answer:** Bayes theorem relates a prior probability and evidence to a posterior: `P(C|X)=P(X|C)P(C)/P(X)`. Here C is a class and X is an observed feature. The prior expresses the class probability before seeing X; the likelihood expresses how probable X is for that class; the posterior is the updated class probability.

With equal error costs, a Bayesian classifier selects the class with the largest posterior. The denominator is common across classes for the same X, so likelihood × prior can be compared. The rule depends on having correct or sufficiently accurate probabilities. If error costs are unequal, minimizing expected loss can give a different decision.

## 9. Exam-day checking habits

- For matrix problems, check dimensions, signs, transpose and normalization.
- For image size, separate pixels, bits, bytes, kB and KiB; state bit depth and compression assumptions.
- For a DFT with the unnormalized forward convention, check the zero-frequency coefficient against the sum of input samples.
- For a normalized histogram, check that the proportions sum to 1.
- For stereo, make sure f and disparity use compatible units and depth uses the baseline's length unit.
- For a probability, check that the result is between 0 and 1 and that conditional probabilities are written in the correct direction.
