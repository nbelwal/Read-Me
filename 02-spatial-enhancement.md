# Spatial enhancement and filtering

[Contents](README.md) | [Previous: digital images](01-digital-images.md) | [Next: transforms](03-transforms.md)

## 1. Enhancement, brightness and contrast

Image enhancement modifies an image to make it more suitable for a task or easier to view. It may increase contrast, reduce noise or emphasize edges. **Brightness** describes overall lightness; **contrast** describes the separation between light and dark areas. Increasing brightness does not necessarily increase contrast.

Spatial-domain methods operate on pixels directly: `g(x,y) = T[f(x,y)]`. A point operation depends on the corresponding pixel alone; a neighbourhood operation uses surrounding pixels. Frequency-domain methods first transform the image and modify transform coefficients; see [frequency filtering](04-frequency-restoration-colour.md).

**Contrast stretching** maps a narrow range of intensities to a wider range. For input levels between `r_min` and `r_max`, a simple mapping to 0…`L-1` is `s = (r-r_min)(L-1)/(r_max-r_min)`; clip or handle outside values according to the chosen mapping. Example: map values 50 and 150 to 0 and 255, making intermediate differences more visible. The formula requires `r_max > r_min`.

## 2. Histograms

A histogram counts the pixels at each intensity. Its normalized form is `p(r_k) = n_k/N`, where `n_k` is the count at level `r_k` and `N` is the total pixel count. The probabilities add to 1.

Example: `[0,1,1,2; 0,0,2,3]` has counts `3,2,2,1` and normalized values `3/8,2/8,2/8,1/8` for levels 0–3. A histogram describes intensity distribution but not where the pixels occur.

### Histogram equalization: worked example

Equalization remaps intensities using the cumulative distribution to spread values across the available range. For `L` levels, one common discrete rule is `s_k = round((L-1) × CDF(r_k))`; a question may prescribe a different rounding convention.

Use 4 intensity levels and 8 pixels, with counts `[3,2,2,1]`:

| Input level | Count | CDF | New level, rounded |
| ----------: | ----: | --: | -----------------: |
|           0 |     3 | 3/8 |                  1 |
|           1 |     2 | 5/8 |                  2 |
|           2 |     2 | 7/8 |                  3 |
|           3 |     1 |   1 |                  3 |

The new histogram has counts `[0,3,2,3]`. A discrete equalized histogram need not be perfectly flat because counts and levels are discrete. **Histogram matching** goes further: it maps the input to approximate a specified target histogram, rather than seeking the distribution produced by equalization.

## 3. Smoothing filters

A filter uses a small window or mask on an image and moves it across the image. A 3 × 3 **mean filter** replaces the centre with the average of nine values; its weights are all `1/9`. It reduces some noise but blurs edges.

A **median filter** sorts the neighbourhood values and replaces the centre with the middle value. It is particularly effective against isolated salt-and-pepper noise and can preserve edges better than a mean filter. It is nonlinear, unlike the ordinary mean filter.

Example: the values `[2,3,4; 3,20,5; 4,5,8]` total 54, so the mean is 6. Sorted values are `2,3,3,4,4,5,5,8,20`; the median is 4.

## 4. Sharpening and the Laplacian

Sharpening emphasizes rapid intensity changes such as edges and can also emphasize noise. The 2-D Laplacian is `∇²f = ∂²f/∂x² + ∂²f/∂y²`. The four-neighbour discrete approximation is the sum of the four neighbours minus four times the centre:

```text
 0  1  0
 1 -4  1
 0  1  0
```

With that sign convention, sharpen using `g = f - ∇²f`; the equivalent sharpening mask is `[[0,-1,0],[-1,5,-1],[0,-1,0]]`. An opposite-sign Laplacian uses the opposite combination. For centre 100 and four neighbours each 80, `∇²f = 320-400 = -80`, so `g = 180` before any clipping. Values outside the image range need suitable clipping or rescaling.

## Exam practice

- Explain the role of histogram equalization and the limits of a perfectly flat output (December 2024).
- Explain histogram matching with an example (June 2024).
- Develop a Laplacian sharpening mask from second derivatives (December 2024 and December 2025).
- Compare smoothing and sharpening; compare mean and median filters.

## 5. Worked lesson: why enhance an image?

A dark photograph can contain a subject even though its details are hard to distinguish. Enhancement changes the image so the details are more useful for viewing or a later task. The result depends on the goal: an image made visually attractive is not automatically best for measuring an object.

**Brightness** concerns overall lightness. If many values are increased, the image generally looks brighter. **Contrast** concerns differences between areas. If adjacent regions have intensities 100 and 110, their difference is 10; mapping them to 50 and 200 increases the difference to 150. Increasing both by the same amount may increase brightness while leaving their difference unchanged, unless clipping occurs.

### Point and neighbourhood operations

A point operation calculates each output from the corresponding input value. Example: map a narrow input interval to a wider output interval for contrast stretching. A neighbourhood operation uses nearby pixel values. Example: replace the centre of a 3 × 3 window with its mean or median. This distinction is useful when writing what a technique actually *does*.

### Contrast stretching: numerical steps

Suppose the important input intensities range from 50 to 150, and we map them linearly to the 8-bit range 0 to 255. For a value `r=90`:

`s=(90-50) × 255 / (150-50) = 102`.

Thus 50 maps to 0, 90 to 102, and 150 to 255. The increased separation can make differences within the selected range easier to see. Values outside the range must be handled by the chosen rule, often clipping; stretching may also amplify noise.

## 6. Understanding histograms and equalization

A histogram answers **how many pixels have each intensity**, not where those pixels are located. Two differently arranged images can have the same histogram. A dark image may have many counts near 0; a low-contrast image may have counts concentrated in a narrow part of the range.

For the image `[[0,0,1],[1,2,3]]`, there are 6 pixels. Counts at levels 0, 1, 2 and 3 are 2, 2, 1 and 1. Dividing each count by 6 gives the normalized histogram. Its entries add to one; this is a useful arithmetic check.

**Equalization works from the cumulative distribution.** For level 1 in the four-level example above, 3 pixels have level 0 and 2 have level 1, so the cumulative proportion through level 1 is `5/8`. Multiplying by the highest output level gives `3 × 5/8 = 1.875`, rounded to 2 using the chosen rule. Repeat for each level. Different textbooks or questions may specify rounding or a modified mapping, so state the rule used.

The process often improves contrast, but it can change the appearance of noise or brightness and does not guarantee a flat discrete histogram. **Histogram matching** instead chooses a mapping to approximate a desired target distribution; it is useful when an output should resemble a reference's intensity distribution.

## 7. Filtering: follow the calculation

### Mean versus median in the presence of an extreme value

Consider the window `[[10,10,10],[10,200,10],[10,10,10]]`. The mean is `(8×10+200)/9 ≈ 31.11`, whereas the sorted middle value is 10. The median rejects this isolated extreme value more effectively in this example. A mean filter also changes the neighbours as its window moves across the image; it may blur an edge because it mixes values from both sides. At image borders, the implementation must specify how missing neighbours are handled.

For `[[2,3,4],[3,20,5],[4,5,8]]`, the total is 54 and mean is 6. Sorting gives `2,3,3,4,4,5,5,8,20`; the fifth value is the median, 4.

### From second derivative to a Laplacian mask

For a centre value `f(x,y)`, approximate the horizontal second derivative as `f(x+1,y)+f(x-1,y)-2f(x,y)`. Do the same vertically and add them. The result is the four-neighbour sum minus `4f(x,y)`, giving the mask in Section 4. Subtracting this Laplacian from the original adds emphasis to rapid changes. If an exam uses the negative mask, add its output instead; explain your convention.

**Model comparison for a 5-mark question:** Smoothing reduces small variations and can suppress noise; mean and median are examples. Sharpening emphasizes intensity changes and can make boundaries clearer; a Laplacian-based method is an example. Smoothing may blur edges, while sharpening can amplify noise. Include a simple application for each.
