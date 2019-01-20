# Maintaining the project

## Kanban
Use [Kanban project](https://github.com/paulz/PerspectiveTransform/projects/1) to track pending work:

## Architecture
1. Code coverage is maintained at 100%, see [codecov.io](https://codecov.io/gh/paulz/PerspectiveTransform) report.
1. Single workspace builds Example app and the development pod as a dependency.
2. Cocoapods are not checked, see [benefits ignoring Pods](https://guides.cocoapods.org/using/using-cocoapods.html#benefits-of-ignoring-the-pods-directory)
3. Travis runs fast parallelizing multiple jobs on several iOS simulators and Mac OS using build cache.
4. Travis deploys tagged release and verifies `pod lib lint`.
5. Carthage compatible, release is made by Carthage archive.
6. Cocoapods and Bundle dependencies maintained up-to-date monthly by Cron Job.


## Xcode Workspace
1. Install dependencies
 ```
 cd Example
 pod install
 ```
2. Open workspace
`open Example/PerspectiveTransform.xcworkspace`
3. Autofix Xcode warnings by updating the Pods project to recommended settings and migrating to Swift 4.2. Verify that does not produce code changes

### `Framework` scheme
Build the PerspectiveTransform pod and run unit specs.

### `Example` scheme
1. Run should open the app with two tabs:
   1. Drag text field corners, it should allow text editing
   2. Tap to see the animation snapping sky in the frame of iPad.
2. The test `Cmd-U` should run both Framework Unit Specs and App Specs

### `Open CV Tests` scheme
`OpenCV OSX Tests` target should pass tests on Mac OS

### `Visual.playground`
Verify all pages work with Live View open in the assistant editor window.

## Tests
1. Unit Specs run fast without host app against the dynamic swift framework
2. App Specs
   * Snapshot test against the expected image
   * Performance test
   * Accelerate framework test using Apple’s implementation of LAPACK: Linear Algebra PACKage
, see [dgetrs()](http://www.netlib.org/lapack/explore-html/dd/d9a/group__double_g_ecomputational_ga58e332cb1b8ab770270843221a48296d.html#ga58e332cb1b8ab770270843221a48296d)
   * Algebraic method test to compare with the known solution
3. OpenCV test on Mac compares the result with [findHomography](https://docs.opencv.org/4.0.0/d9/d0c/group__calib3d.html#ga4abc2ece9fab9398f2e560d53c8c9780) method

## [Travis](https://travis-ci.org/paulz/PerspectiveTransform) build
### Multiple Environments
1. iPhone X to report coverage and deploy releases
2. Mac OS to run tests and compare with OpenCV implementation. Also runs `pod lib lint`
3. Other iOS simulators to run tests in parallel

`pod lib lint` should pass without warnings. When it fails Travis will rerun it with verbose output and will keep the generated workspace for inspection, see [lint retry with verbose](https://github.com/paulz/PerspectiveTransform/blob/1b55c17de8bb3e4b52cf3a62f991f96afe4b0f68/.travis.yml#L45)

Travis runs [build monthly via Cron Job](https://travis-ci.org/paulz/PerspectiveTransform/settings) and fails if dependencies are outdated.

### Build time optimizations
1. git shallow clone
2. cache cocoapods, bundler, brew
3. pod repo update is done by git pull only once
4. link cached brew package instead of installing

## Debug Travis Failures

* Delete [build cache](https://travis-ci.org/paulz/PerspectiveTransform/caches) after updating Podfile
* Debug Travis job using curl command and ssh to the build machine using tmux session

### Create a temporary branch `fix-travis`

Prepare environment, copy Xcode destination from Travis log
```
export TRAVIS_XCODE_WORKSPACE=Example/PerspectiveTransform.xcworkspace
export TRAVIS_XCODE_SCHEME=Example
export XCODE_DESNITATION='platform=iOS Simulator,name=iPhone 8' 
```

Run locally the same script command without `xcpretty`:

`xcodebuild test -workspace "$TRAVIS_XCODE_WORKSPACE" -scheme "$TRAVIS_XCODE_SCHEME" -destination "$XCODE_DESNITATION"`