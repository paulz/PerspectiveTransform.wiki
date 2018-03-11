We are trying to place overlay sky image on top of a photograph of iPad to fit into iPad screen.

![Example with overlay](https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/withOverlay-example.png)

### Using container image:
![Container image](https://raw.githubusercontent.com/paulz/PerspectiveTransform/master/Example/Tests/container.jpg)

### and overlay image:
![Ovelay image](https://raw.githubusercontent.com/paulz/PerspectiveTransform/master/Example/Tests/sky.jpg)

## SVG pattern
We can construct SVG file trying to fill polygon with pattern from image:
![SVG with overlay](https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/svg-in-xcode-preview.png)

## SVG polygon
We can use SVG to define corners of the polygon.
![SVG with overlay](https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/svgAsVisibleOnGitHub.png)

After we constructed SVG using graphics editor we can get corners of the polygon from SVG file:
[Example/Tests/with-overlay.svg](https://github.com/paulz/PerspectiveTransform/blob/master/Example/Tests/with-overlay.svg)
and we can see points:
```
points="377.282671 41.4352201 459.781253 251.836131 193.321418 330.023027 108.315837 80.1687782 "
```