# Tests
1. Unit Specs run fast without host app against the dynamic swift framework
2. App Specs
   * Snapshot test against the expected image
   * Performance test
   * Accelerate framework test using Apple’s implementation of LAPACK: Linear Algebra PACKage
, see [dgetrs()](http://www.netlib.org/lapack/explore-html/dd/d9a/group__double_g_ecomputational_ga58e332cb1b8ab770270843221a48296d.html#ga58e332cb1b8ab770270843221a48296d)
   * Algebraic method test to compare with the known solution
3. OpenCV test on Mac compares the result with [findHomography](https://docs.opencv.org/4.0.0/d9/d0c/group__calib3d.html#ga4abc2ece9fab9398f2e560d53c8c9780) method
