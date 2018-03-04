# Perspective Transform is Homography Matrix

Using one of the Swift built-in Apple frameworks: [SIMD](https://developer.apple.com/library/content/releasenotes/General/iOS90APIDiffs/Swift/simd.html). [Single Instruction Multiple Data](https://en.wikipedia.org/wiki/SIMD).

Draw Latex equations to create base vector matrix from 4 vectors:

```TeX
B=\begin{bmatrix} { x }_{ 1 } & { x }_{ 2 } & { x }_{ 3 } 
\\ y_{ 1 } & y_{ 2 } & { y }_{ 3 } 
\\ 1 & 1 & 1 \end{bmatrix}

\\ S={ B }^{ -1 }\times
\begin{bmatrix} { x }_{ 4 } \\ { y }_{ 4 } \\ 1 \end{bmatrix}
\times
\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}

\\ M=B\times S
```

![Latex PNG](http://latex2png.com/output/latex_8d45e0a21d3e9bb2f43e0406bc7c95ea.png)

[![Another rendition](https://latex.codecogs.com/gif.view?B%3D%5Cbegin%7Bbmatrix%7D%20%7B%20x%20%7D_%7B%201%20%7D%20%26%20%7B%20x%20%7D_%7B%202%20%7D%20%26%20%7B%20x%20%7D_%7B%203%20%7D%20%5C%5C%20y_%7B%201%20%7D%20%26%20y_%7B%202%20%7D%20%26%20%7B%20y%20%7D_%7B%203%20%7D%20%5C%5C%201%20%26%201%20%26%201%20%5Cend%7Bbmatrix%7D%20%5C%5C%20S%3D%7B%20B%20%7D%5E%7B%20-1%20%7D%5Ctimes%20%5Cbegin%7Bbmatrix%7D%20%7B%20x%20%7D_%7B%204%20%7D%20%5C%5C%20%7B%20y%20%7D_%7B%204%20%7D%20%5C%5C%201%20%5Cend%7Bbmatrix%7D%20%5Ctimes%20%5Cbegin%7Bbmatrix%7D%201%20%26%200%20%26%200%20%5C%5C%200%20%26%201%20%26%200%20%5C%5C%200%20%26%200%20%26%201%20%5Cend%7Bbmatrix%7D%20%5C%5C%20M%3DB%5Ctimes%20S)]()