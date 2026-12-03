# Digital images, acquisition and resolution

[Contents](README.md) | [Next: spatial enhancement](02-spatial-enhancement.md)

## 1. What is a digital image?

An image can be represented as a two-dimensional function `f(x,y)`, where `(x,y)` is a position and `f` is its intensity. A **digital image** uses a discrete grid of positions and discrete intensity values. Each grid element is a pixel. A 3-row by 4-column image has 12 pixels.

A one-dimensional signal depends on one variable, for example sound amplitude `s(t)` or a row of pixels `f(x)`. A two-dimensional signal depends on two spatial variables, as with `f(x,y)`. A colour image may store several values (channels) at each position.

**Digital image processing** uses algorithms to manipulate digital images. **Computer vision** extracts information about a scene from images, such as object identity or location. They work together: denoising an image is processing; detecting a pedestrian in it is a vision task.

## 2. Acquisition and processing systems

Image acquisition captures information from a scene using illumination or emitted energy, a sensor, and a recording system. The sensor signal can then be digitized. Examples include a digital camera and an X-ray detector.

- **Direct imaging:** the image is formed or captured directly from radiation associated with the scene, such as a conventional photograph using visible light.
- **Indirect imaging:** an image is reconstructed or formed from measurements that are not simply a direct picture, such as CT reconstruction from multiple X-ray measurements. Exact classifications depend on how a system is defined; explain the acquisition mechanism in an exam.
- **Optical processing:** operations are performed using optical components and light, for example lenses or optical filters.
- **Analog processing:** image information is processed as a continuous electrical or other analog signal, such as processing an analog video signal.
- **Digital processing:** a computer processes sampled and quantized image values, for example a median filter on a digital photograph.

Typical pipeline: scene and illumination -> sensor/acquisition -> digitization -> preprocessing/enhancement -> segmentation/features -> recognition or output. Not every system uses every step or the same order.

## 3. Sampling and quantization

**Sampling** selects discrete spatial positions on a grid. It determines the image dimensions and affects spatial resolution. **Quantization** maps the measured intensity at each sampled position to one of a finite set of levels; it affects intensity resolution.

For `b` bits per pixel, there are `L = 2^b` possible levels. Four bits give 16 levels numbered 0 through 15. Eight-bit grayscale typically has 256 levels, 0 black to 255 white.

Low spatial sampling may lose fine details or create aliasing: distinct patterns can appear indistinguishable. Coarse quantization can cause visible bands and rounding error. More samples or levels require more data, and cannot recover detail that the sensor never captured.

### Sampling theorem

For an ideal band-limited one-dimensional signal with maximum frequency `f_max`, a sampling rate above `2 f_max` samples per unit avoids aliasing; the ideal Nyquist boundary is `2 f_max`, with practical margin normally used. For an image, apply the idea in each spatial direction, under the relevant band-limiting assumptions. A cycle is a full repetition of a pattern; samples per cycle are not the same thing as pixels per image.

**Example (June 2026 style):** a 4-inch side is 101.6 mm. A maximum spatial frequency of 5 cycles/mm requires at least 10 samples/mm at the ideal Nyquist rate, or 1,016 samples across that side (practically use a margin). Thus 256 samples across the side are not enough to represent all content up to that stated frequency without aliasing. The original paper says “better quality”; two samples per highest-frequency cycle are the theoretical minimum, not a guarantee of good quality.

## 4. Image types and formats

- **Binary:** two values, commonly black and white; ideal minimum storage is 1 bit/pixel.
- **Grayscale:** one intensity channel, commonly 8 bits/pixel.
- **True colour:** multiple colour channels, often 8 bits each for RGB, or 24 bits/pixel.
- **Pseudocolour:** colours are assigned to grayscale or other scalar values to make patterns easier to interpret, for example a temperature map. The colours do not necessarily represent the scene's natural colours.
- **Vector representation:** shapes are stored as geometric objects; a raster/pixel image stores a grid of samples. They are different representations with different editing and scaling properties.

JPEG, PNG, TIFF and BMP are image file formats. A format specifies how an image and associated information are stored; compression, metadata, headers and padding affect actual file size. JPEG typically uses lossy compression; PNG supports lossless compression.

## 5. Resolution, dimensions and storage

Pixel resolution is the total number of pixels: `width × height`. Aspect ratio is `width:height`. PPI is pixels per inch; DPI describes dots per inch in a printing context, although terms are sometimes used loosely in questions.

Uncompressed pixel data, ignoring headers and row padding:

`bits = width × height × bits per pixel`
`bytes = bits / 8`; `1 kB = 1,000 bytes`; `1 KiB = 1,024 bytes`.

**Repeated December 2023 / June 2024 question:** aspect ratio 6:2, total 480,000 pixels. Let width `3x` and height `x`: `3x² = 480,000`, so `x = 400`. Dimensions are **1,200 × 400**. Assuming 8-bit grayscale, uncompressed pixel data is **480,000 bytes = 468.75 KiB**. The paper must specify, or the answer must state, the bit depth.

**Binary example (June 2026):** `2048 × 2048 × 1 bit = 4,194,304 bits = 524,288 bytes = 512 KiB`, without overhead.

**PPI example (December 2024):** 1080 × 1920 pixels and a 5-inch diagonal. `PPI = √(1080² + 1920²)/5 ≈ 440.6 pixels/inch`.

**Caution:** June 2026 asks for ratio 6:2 and 640,000 pixels. If the ratio is exact, integer dimensions would be `3n × n`, requiring `3n² = 640,000`, which has no integer solution. Approximate dimensions are 1,385.64 × 461.88; state that no exact whole-pixel solution exists rather than claiming rounded values satisfy both conditions exactly.

**DPI wording:** At 500 samples/inch, an image 5 × 8 inches has `2500 × 4000 = 10,000,000` samples. If 500 instead denotes a maximum *spatial frequency* in cycles/inch, the Nyquist requirement is at least 1,000 samples/inch; identify the assumption rather than treating cycles as samples.

## Exam practice

- Explain sampling and quantization with one example each (June 2025).
- Compare direct and indirect imaging (December 2024).
- Calculate dimensions and storage given aspect ratio and pixel count; specify bit depth.
- Explain spatial and intensity resolution and give a consequence of inadequate sampling.

## 6. Learn it step by step: from a scene to an image

Imagine photographing a handwritten page. The page reflects light; a lens directs that light onto the camera sensor. The sensor produces electrical measurements, which are converted into digital values. The final picture is a rectangular array of numbers. Processing those numbers can make the writing clearer or help a system recognize the words.

For an 8-bit grayscale image, a pixel value of 0 is black, 255 is white and intermediate values are shades of gray. In an RGB image, a pixel normally has three numbers, one per channel. The coordinate `(x,y)` tells us *where* a measurement is; the stored number tells us *what intensity* was assigned there.

### Acquisition: direct and indirect examples

An ordinary camera forms a visible-light image of a scene on its sensor. In CT, measurements from many X-ray paths are processed to reconstruct a cross-sectional image. Both need sensors and processing, but CT requires an explicit reconstruction from measurements. If an exam asks for comparison, explain the path from physical measurements to the image, rather than only listing examples; the terms “direct” and “indirect” can be used differently for different systems.

### From continuous to discrete: two separate choices

Imagine we observe a smooth change in brightness across a page. First, divide the page into a grid and measure brightness at selected positions: this is **sampling**. Next, select the allowed stored value closest to each measurement: this is **quantization**. We can use a fine grid with few intensity levels, or a coarse grid with many levels. The two decisions are related to different kinds of resolution.

| Question               | Sampling                        | Quantization              |
| ---------------------- | ------------------------------- | ------------------------- |
| What becomes discrete? | Spatial positions               | Intensity values          |
| Main consequence       | Finite pixel grid               | Finite number of levels   |
| Example                | 1,200 columns × 400 rows       | 256 levels for 8 bits     |
| Typical error          | Aliasing or lost spatial detail | Rounding error or banding |

**Exam answer, 5–10 marks:** Define digitization. Draw `continuous image → sampling → quantization → digital image`. Give one example of each step and explain spatial versus intensity resolution. Include `L=2^b` if bit depth is relevant.

## 7. Resolution numericals in detail

### A. Aspect ratio and storage

The pasted December 2023 and June 2024 papers ask about a grayscale image with ratio 6:2 and 480,000 pixels.

1. Simplify 6:2 to 3:1. Let width = `3x`, height = `x`.
2. Use total pixels: `3x × x = 480,000`, so `x²=160,000` and `x=400`.
3. Width = `1,200` pixels; height = `400` pixels.
4. The bit depth was not specified. Assuming 8 bits/pixel, raw size = `1,200 × 400 × 8 = 3,840,000 bits`.
5. Divide by 8: `480,000 bytes`. Divide by 1,024 for `468.75 KiB`. File headers, padding and compression can change an actual file's size.

### B. Display pixel density

For a 1,080 × 1,920 display with a 5-inch diagonal, find diagonal pixels by Pythagoras: `√(1,080²+1,920²) ≈ 2,202.91 pixels`. Divide by 5: **approximately 440.6 PPI**. We use the diagonal pixel count because the supplied physical measurement is the diagonal; dividing either side by 5 would use mismatched measurements.

### C. Nyquist example and assumptions

A June 2026 question uses 4 × 4 inches and 5 cycles/mm. Convert one side: `4 × 25.4 = 101.6 mm`. Interpreting 5 cycles/mm as the highest frequency to preserve, the theoretical sampling limit is at least `2 × 5 = 10 samples/mm`, or 1,016 samples along each side. A 256 × 256 image has only about `256/101.6 ≈ 2.52 samples/mm`, below that ideal requirement. Practical capture generally uses a margin and suitable anti-alias filtering. The result is a theoretical sampling comparison, not a guarantee that a particular medical image has diagnostic quality.

### D. Bits, bytes and labels

An 8-bit pixel occupies one byte; an ideal binary pixel uses one bit. A 2,048 × 2,048 binary image therefore needs `4,194,304 bits / 8 = 524,288 bytes = 512 KiB`. A format may store it differently. Also, **kB** uses 1,000 bytes and **KiB** uses 1,024, so 240,000 bytes is 240 kB or 234.375 KiB.

## 8. Compare related fields

**Computer graphics** creates an image from a model or description, for example rendering a 3-D scene. Image processing transforms an existing image, such as improving contrast. **Machine vision** applies image acquisition and analysis to practical tasks, such as inspecting products on a production line. **Video processing** works with sequences of frames and can use their relationships over time. These areas overlap: a vision system may use image processing before making a decision.
