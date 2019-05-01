There are several solutions to the problem are known to the author:

1. This PerspectiveTransform, using matrixes based on [SIMD Framework](https://developer.apple.com/documentation/accelerate/simd) - [Single instruction, multiple data](https://en.wikipedia.org/wiki/SIMD).
2. Linear Equation using Apple `Accelerate` Framework is slow as it solves a generic polynomial.
3. An algebraic solution, which is spelled out linear equation calculations in [a bunch of ugly code](https://github.com/paulz/PerspectiveTransform/blob/3eae4ebdf9f550675f3359039e0976f01d08a5e8/Example/Tests/QuadrilateralCalc.swift#L73).
4. OpenCV, which requires large library installation (~250Mb) and is about 15-20 times slower.
5. Apple Core Image filters from `CICategoryGeometryAdjustment` suitable for UIImage transformations are slow and not applicable to views. See [CIPerspectiveTransform](https://developer.apple.com/library/archive/documentation/GraphicsImaging/Reference/CoreImageFilterReference/index.html#//apple_ref/doc/filter/ci/CIPerspectiveTransform) and [CIPerspectiveCorrection](https://developer.apple.com/library/archive/documentation/GraphicsImaging/Reference/CoreImageFilterReference/index.html#//apple_ref/doc/filter/ci/CIPerspectiveCorrection)
 

## Perspective Transformation

The homography is calculated here by constructing base homogeneous vectors. Since Homography=projective transformation=projectivity=collineation.

See paper on [2D projective transformations (homographies)](https://ags.cs.uni-kl.de/fileadmin/inf_ags/3dcv-ws11-12/3DCV_WS11-12_lec04.pdf)

See [Interactive Calculator in Javascript using CSS transform](http://jsfiddle.net/dFrHS/3/)

## Linear Equation

### Using `Accelerate` Framework.

See this blog on  [Solving Linear Equations with Accelerate](http://connor-johnson.com/2015/10/17/solving-linear-equations-with-swift-and-accelerate/).

Unfortunately Accelerate is C-based and involve pointers:
```
dgetrs_( UnsafeMutablePointer(mutating: $0), &N, &NRHS, &inMatrix, &LDA, &pivots, &solution, &LDB, &error )
```
And this approach is slow as it taking generic solution. It runs 5 times slower on average then the best methods, see [AccelerateSolvePerfTest](https://github.com/paulz/PerspectiveTransform/blob/master/Example/Tests/AccelerateSolvePerfTest.swift#L37)

### Algebraic

See [QuadrilateralCalc.swift](https://github.com/paulz/PerspectiveTransform/blob/master/Example/Tests/QuadrilateralCalc.swift#L69) with working example, that looks like:
```swift
        let a = -H*(x2a*x3a*y14 + x2a*x4a*y31 - x1a*x4a*y32 + x1a*x3a*y42)
        let b = W*(x2a*x3a*y14 + x3a*x4a*y21 + x1a*x4a*y32 + x1a*x2a*y43)
        let c = H*X*(x2a*x3a*y14 + x2a*x4a*y31 - x1a*x4a*y32 + x1a*x3a*y42) - H*W*x1a*(x4a*y32 - x3a*y42 + x2a*y43) - W*Y*(x2a*x3a*y14 + x3a*x4a*y21 + x1a*x4a*y32 + x1a*x2a*y43)

        let d = H*(-x4a*y21*y3a + x2a*y1a*y43 - x1a*y2a*y43 - x3a*y1a*y4a + x3a*y2a*y4a)
        let e = W*(x4a*y2a*y31 - x3a*y1a*y42 - x2a*y31*y4a + x1a*y3a*y42)
        let f1 = (x4a*(Y*y2a*y31 + H*y1a*y32) - x3a*(H + Y)*y1a*y42 + H*x2a*y1a*y43 + x2a*Y*(y1a - y3a)*y4a + x1a*Y*y3a*(-y2a + y4a))
        let f2 = x4a*y21*y3a - x2a*y1a*y43 + x3a*(y1a - y2a)*y4a + x1a*y2a*(-y3a + y4a)
        let f = -(W*f1 - H*X*f2)
```

## OpenCV

[OpenCV](https://opencv.org) (Open Source Computer Vision Library) provides two possible solutions: find homography and get perspective transform. See [Perspective Transform & Homography Matrix](https://github.com/vivekseth/blog-posts/tree/master/Difference-between-perspective-transform-homography-essential-matrix-fundamental-matrix#perspective-transform--homography-matrix) compared in computer graphics.

### findHomography

Find Homography method:

```C++
Mat cv::findHomography	( InputArray 	srcPoints,
                          InputArray 	dstPoints,
                          int           method = 0,
                          double 	ransacReprojThreshold = 3,
                          OutputArray 	mask = noArray(),
                          const int 	maxIters = 2000,
                          const double 	confidence = 0.995 )
```

See [OpenCV findHomography() documentation](https://docs.opencv.org/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html?highlight=findhomography#Mat%20findHomography(InputArray%20srcPoints,%20InputArray%20dstPoints,%20int%20method,%20double%20ransacReprojThreshold,%20OutputArray%20mask))

It solves generic plane homography in 3D space and thus is less efficient for 2D projection. It runs 20 times slower on average than other methods, see [OpenCVPerformanceTest.swift](https://github.com/paulz/PerspectiveTransform/blob/master/Example/OpenCV-OSX-Tests/OpenCVPerformanceTest.swift#L39). And from the maximum iterations parameter, we can infer it uses a cycle of multiple approximations to find the solution.

### getPerspectiveTransform

From [the latest docs getPerspectiveTransform](https://docs.opencv.org/modules/imgproc/doc/geometric_transformations.html#getperspectivetransform)
returns 3x3 perspective transformation for the corresponding 4 point pairs.
```C++
Mat cv::getPerspectiveTransform	(const Point2f src[], const Point2f dst[])	
```

This method is more efficient than the previous, but still [15 times slower](https://github.com/paulz/PerspectiveTransform/blob/master/Example/OpenCV-OSX-Tests/OpenCVPerformanceTest.swift#L31) then matrix or algebraic solutions. Relies on linear equations solutions even less generic.

## Core Image Filter

See blog [A Look at Perspective Transform and Correction With Core Image](https://dzone.com/articles/a-look-at-perspective-transform-correction-with-co). Core Image framework provides image detectors such as [CIRectangleFeature](https://developer.apple.com/documentation/coreimage/cirectanglefeature) to find image features, in this case, a perspective rectangle. However, rendering PNG image on top of JPEG will either inflate a JPEG size or likely to lose the sharpness of PNG. 