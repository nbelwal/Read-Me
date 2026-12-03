# Computer vision, cameras and segmentation

[Contents](README.md) | [Previous: frequency, restoration and colour](04-frequency-restoration-colour.md) | [Next: learning and classification](06-learning-classification.md)

## 1. Computer vision pipeline

Computer vision extracts information from images or video: what objects are present, where they are, and how they move. A typical pipeline is acquisition -> preprocessing -> segmentation/detection -> feature extraction -> recognition/classification -> decision. Deep networks can learn features and combine stages. Challenges include lighting changes, viewpoint, occlusion, blur and similar-looking objects. Uses include healthcare, robotics, autonomous vehicles and industrial inspection.

## 2. Pinhole camera and perspective projection

The pinhole model relates a 3-D scene to a 2-D image through rays passing through one point. A physical image plane behind the opening produces an inverted image. A virtual plane in front simplifies the signs. For a camera-centred point `(X,Y,Z)` and focal length `f`, ideal virtual-plane projection is `x=fX/Z`, `y=fY/Z`. Objects at greater depth appear smaller for otherwise comparable geometry. Real lenses introduce effects such as distortion.

**Example:** `f=2`, `X=4`, `Z=8` gives `x=1`; if `Z=16`, `x=0.5`, using consistent units.

## 3. Calibration and homography

**Calibration** estimates intrinsic parameters such as focal length and principal point, plus lens distortion, and extrinsic parameters describing rotation and translation relative to a world coordinate system. Multiple views of a known checkerboard pattern are often used. Calibration supports metric measurement, projection and multi-camera geometry.

A **homography** maps points on a plane between views, represented up to nonzero scale by a 3 × 3 matrix: `[x',y',w']ᵀ ~ H[x,y,1]ᵀ`. Divide by `w'` to obtain ordinary image coordinates. It can rectify an angled photograph of a document or align views of a flat surface. A single homography does not generally model arbitrary 3-D points under camera translation; pure camera rotation is an important special case.

## 4. Stereo vision and depth

Two cameras see a scene from different viewpoints. Find corresponding points, then use their displacement (**disparity**) to estimate depth. In rectified images, corresponding points lie on the same horizontal row. Under the standard rectified model, `d=x_L-x_R` and `Z=fB/d`, where f is focal length in pixels, B is baseline in metres and d is disparity in pixels.

Example: `f=800 px`, `B=0.1 m`, `d=40 px` gives `Z=2 m`. Smaller disparity corresponds to greater depth under this model. A larger baseline can improve disparity sensitivity but may make matching and occlusion harder. Calibration is necessary for reliable geometry. A single image can use cues such as perspective or known object size, but depth can be ambiguous.

**Epipolar geometry:** a point in one view corresponds to a point on a particular epipolar line in the other view. Rectification makes the corresponding epipolar lines horizontal. Difficulties include occlusion, repeated patterns, textureless areas and calibration errors.

## 5. Optical flow and Lucas–Kanade

Optical flow is the apparent motion of image brightness patterns between frames, caused by object motion, camera motion or both. It is not necessarily identical to true 3-D motion. With approximately constant brightness and small motion, the constraint is `I_x u + I_y v + I_t = 0`, where `u,v` are horizontal/vertical flow and the I terms are spatial and temporal intensity derivatives. One pixel provides one equation for two unknowns.

Lucas–Kanade assumes a small neighbourhood has approximately the same motion, combines its pixel equations and estimates `(u,v)` using least squares. It works best with small motion, brightness consistency and enough texture; it struggles with occlusion, large changes and uniform regions. Pyramidal methods can handle larger displacements. Applications include tracking, navigation, stabilization and video analysis.

## 6. Segmentation and edge detection

Segmentation divides an image into meaningful regions. Region-based methods group pixels with similar properties; **region growing** chooses seed pixels, tests neighbours for similarity, and continues until no more qualify. Results depend on seed and threshold and can be affected by noise, poor contrast and uneven lighting.

Edge detection looks for rapid intensity changes that may mark object boundaries. Sobel and Prewitt use gradient masks; Laplacian uses a second derivative; Canny combines smoothing, gradient calculation, non-maximum suppression and threshold-based edge linking. Sobel is simple; Canny often produces thinner connected edges but requires more computation and parameter selection. Edge-based segmentation may link detected edges into region boundaries; noise and gaps make it difficult.

## 7. Features and object detection

A feature vector is a collection of measurements used for a task, such as intensity, colour, texture, edge or shape measurements. Classical approaches use designed features; deep neural networks can learn hierarchical features from examples. Object detection both identifies and locates objects, while image classification assigns a category to an image or object. Feature quality, representative labels and enough varied training examples affect performance; more data alone cannot guarantee a good model.

## Exam practice

- Explain pinhole cameras, calibration and homography (June 2025 and December 2025).
- Compare one and multiple cameras, including calibration and placement (June 2025).
- Explain optical flow and Lucas–Kanade (June 2026).
- Compare edge detectors and explain region detection and its challenges (June 2025).

## 8. Computer vision: an example from start to finish

Consider recognizing a handwritten digit. A camera captures a page; preprocessing may reduce noise and resize the image; segmentation separates the digit from its background; features describe its shape; a classifier predicts a digit. Some modern neural networks learn features and classification together, and the stages need not appear as separately implemented modules.

**Classification** answers “what class?”; **detection** typically answers “what and where?”; **segmentation** assigns regions or pixels to meaningful categories or objects. A product inspection system may first improve the image, then find a component, then classify it as acceptable or defective.

## 9. The pinhole camera and projection

A pinhole camera has an opening through which rays pass to an image plane. Rays from the top and bottom of an object cross at the opening, so a physical image behind it is inverted. For a convenient virtual plane in front, an ideal 3-D point `(X,Y,Z)` projects to `x=fX/Z`, `y=fY/Z`, provided `Z` is nonzero and coordinate/sign conventions match the model.

If focal length is 2 units and a point has `X=4`, `Z=8`, its image x-coordinate is `2×4/8=1`. Changing only Z to 16 gives 0.5. Comparable objects farther away project to smaller image sizes. This relationship also shows why a single 2-D projection generally cannot uniquely recover arbitrary 3-D position without further information.

**Four-mark answer:** define the model; draw an object, pinhole and image plane; explain ray crossing and inversion; mention its use in modelling perspective projection.

## 10. Calibration and homography in practice

Intrinsic parameters describe the camera's internal projection, including focal length and principal point. Extrinsic parameters describe the camera pose—rotation and translation—relative to a chosen world frame. Lens-distortion parameters describe departures from the ideal projection. To calibrate, take multiple views of a known pattern, identify corresponding pattern and image points, and estimate parameters that explain the observed projections.

A homography relates planar points between views. A page photographed obliquely may have four corners forming a quadrilateral. Estimate an appropriate homography from corresponding points and map the page to a rectangular view. The matrix acts on homogeneous coordinates, and the result must be divided by its third component. The plane restriction matters: points at different depths in a general moving-camera scene do not all obey one planar homography.

## 11. Stereo depth: complete exam narrative

Single images contain depth cues such as perspective and apparent object size; a single camera moving over time can also use motion and multiple frames. A single image still has ambiguities without extra assumptions. Stereo cameras capture two views from different positions. After calibration and rectification, match a feature in the left image with the same feature in the right, compute horizontal disparity `d=x_L-x_R`, then estimate `Z=fB/d` under the ideal rectified geometry.

For `f=800 pixels`, baseline `B=0.1 m`, disparity `d=40 pixels`, depth is `800×0.1/40=2 m`. If d is 20 pixels, depth becomes 4 m. Focal length and disparity must use compatible pixel units; the result inherits the baseline's length unit.

A larger baseline can improve sensitivity to depth, but makes occlusion and matching harder. Calibration errors lead to depth errors. Textureless surfaces do not provide distinctive matches; repeated windows on a building may produce ambiguous matches. Epipolar geometry constrains a correspondence to a line in the other image, reducing the search; after rectification those lines are horizontal.

For the June 2025 8-mark comparison, define depth perception, discuss single-camera cues and ambiguity, explain stereo and disparity, address placement and calibration, and include advantages and challenges. A two-column comparison and a simple two-camera sketch improve clarity.

## 12. Optical flow and Lucas–Kanade: why a window helps

Optical flow describes apparent motion of brightness patterns in an image sequence. For small displacement and roughly constant brightness, `I(x,y,t)≈I(x+Δx,y+Δy,t+Δt)`. A first-order approximation gives `I_xu+I_yv+I_t=0`. The derivatives describe intensity change horizontally, vertically and over time; u and v describe apparent horizontal and vertical motion.

One equation for a single pixel cannot generally determine both unknown components. Lucas–Kanade assumes pixels in a small window share approximately the same motion. It collects an equation from each pixel and estimates u and v by least squares. A textured window with intensity changes in different directions is more informative than a uniform region or a single straight edge.

Steps: choose a feature and window; estimate derivatives across frames; form the neighbourhood equations; solve for flow; track or otherwise use the estimate. Important limitations include large motion, brightness changes, occlusion and different motions inside the window. Image pyramids can improve the handling of larger displacement. For a 10-mark answer include definition, equation, window assumption, steps, limitations and applications.

## 13. Segmentation and edge algorithms for past-paper answers

An edge is a sharp local intensity change. Sobel and Prewitt use first-derivative approximations, while Laplacian uses second derivatives. Canny smooths, calculates gradients, suppresses non-maxima and links edges using thresholds. Sobel is comparatively simple; Canny can give thin, connected edges but involves more computation and parameter choices. A noisy image, required accuracy and available computation all influence algorithm selection.

**Region growing:** choose a seed, test its neighbours against a similarity rule, add qualifying pixels and repeat. A threshold that is too strict may leave out parts of the object; a loose threshold may include the background. Edge methods seek boundaries, while region methods group similar pixels; real systems can combine them. Applications include segmenting an organ for measurement or identifying regions in a scene. Noise, weak boundaries, uneven lighting and touching objects are common difficulties.

Feature extraction can describe colour, texture or shape; learned deep features provide another approach. In object detection, useful features help separate object classes and locate objects. Training quality depends on accurate labels, varied examples and appropriate evaluation—not just the size of the dataset.
