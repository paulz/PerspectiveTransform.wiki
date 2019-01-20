# Tests
1. [Unit Specs](https://github.com/paulz/PerspectiveTransform/tree/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/Specs) run fast without host app against the dynamic swift framework
2. App Specs compare with image and other solutions on iOS
   * [Snapshot test](https://github.com/paulz/PerspectiveTransform/blob/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/Tests/SnapshotSpec.swift) against [the expected image](https://github.com/paulz/PerspectiveTransform/blob/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/Tests/ReferenceImages/SnapshotSpec/overlay_placement__in_perspective__should_look_as_expected%403x.png)
   * [Performance test](https://github.com/paulz/PerspectiveTransform/blob/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/Tests/PerformanceTest.swift) compares implementation 10000 run against the fastest alternative by the Algebraic method
    ```
    Time average: 0.046 seconds, relative standard deviation: 2.2%
    Time average: 0.049 seconds, relative standard deviation: 4.5%
    ```
   * [Accelerate framework test](https://github.com/paulz/PerspectiveTransform/blob/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/Tests/AccelerateSolvePerfTest.swift#L34) using Apple’s implementation of LAPACK: Linear Algebra PACKage
, see [dgetrs()](http://www.netlib.org/lapack/explore-html/dd/d9a/group__double_g_ecomputational_ga58e332cb1b8ab770270843221a48296d.html#ga58e332cb1b8ab770270843221a48296d)
   * [Algebraic method test](https://github.com/paulz/PerspectiveTransform/blob/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/Tests/QuadrilateralCalc.swift#L49) to compare with the known solution
3. [OpenCV test on Mac](https://github.com/paulz/PerspectiveTransform/blob/ab3321e10a59a4b095cf37275b20fc340270f7f0/Example/OpenCV-OSX-Tests/OpenCV_Spec.swift#L49) compares the result with [findHomography](https://docs.opencv.org/4.0.0/d9/d0c/group__calib3d.html#ga4abc2ece9fab9398f2e560d53c8c9780) method