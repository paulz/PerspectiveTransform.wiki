# Maintaining the project

## Kanban
Use [Kanban project](https://github.com/paulz/PerspectiveTransform/projects/1) to track pending work:

## Architecture
1. Example project builds the development pod
2. Dependencies are not checked, see [benefits ignoring Pods](https://guides.cocoapods.org/using/using-cocoapods.html#benefits-of-ignoring-the-pods-directory)


## Xcode Workspace
`open Example/PerspectiveTransform.xcworkspace`

## Testing on [Travis](https://travis-ci.org/paulz/PerspectiveTransform)
`pod lib lint` should pass without warnings. When it fails Travis will rerun it with verbose output and will keep the generated workspace for inspection, see [lint retry with verbose](https://github.com/paulz/PerspectiveTransform/blob/1b55c17de8bb3e4b52cf3a62f991f96afe4b0f68/.travis.yml#L45)

## Debug Travis Failures
### Create a temporary branch `fix-travis`

Prepare environment, copy Xcode destination from Travis log
```
export TRAVIS_XCODE_WORKSPACE=Example/PerspectiveTransform.xcworkspace
export TRAVIS_XCODE_SCHEME=Example
export XCODE_DESNITATION='platform=iOS Simulator,name=iPhone 8' 
```

Run locally the same script command without `xcpretty`:

`xcodebuild test -workspace "$TRAVIS_XCODE_WORKSPACE" -scheme "$TRAVIS_XCODE_SCHEME" -destination "$XCODE_DESNITATION"`