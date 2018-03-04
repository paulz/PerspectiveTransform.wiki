# Perspective Transform is Homography Matrix

## SIMD Framework
Using [Apple built-in Swift SIMD Framework](https://developer.apple.com/library/content/releasenotes/General/iOS90APIDiffs/Swift/simd.html). See more on [Single Instruction Multiple Data (SIMD)](https://en.wikipedia.org/wiki/SIMD).

We can take advantage of the matrix calculations that framework offers. To calculate transformation we perform one multiplication and one inverse operations. SIMD can parallelize execution of those operations on multiple CPU cores. Result matrix can be calculated as fast as single devision and multiplication.

## Homography Matrix

By definition H is homography matrix when  **x' = H x**

[<img alt="Homography Matrix" src="https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/daum-equations/0.homography_definition.png" width="50%"/>](https://www.codecogs.com/eqnedit.php?latex=\begin{pmatrix}&space;{&space;x&space;}_{&space;1&space;}^{&space;\prime&space;}&space;\\&space;{&space;x&space;}_{&space;2&space;}^{&space;\prime&space;}&space;\\&space;{&space;x&space;}_{&space;3&space;}^{&space;\prime&space;}&space;\end{pmatrix}=\begin{bmatrix}&space;{&space;h&space;}_{&space;11&space;}&space;&&space;{&space;h&space;}_{&space;12&space;}&space;&&space;{&space;h&space;}_{&space;13&space;}&space;\\&space;{&space;h&space;}_{&space;21&space;}&space;&&space;{&space;h&space;}_{&space;22&space;}&space;&&space;{&space;h&space;}_{&space;23&space;}&space;\\&space;{&space;h&space;}_{&space;31&space;}&space;&&space;{&space;h&space;}_{&space;32&space;}&space;&&space;{&space;h&space;}_{&space;33&space;}&space;\end{bmatrix}\times&space;\begin{pmatrix}&space;{&space;x&space;}_{&space;1&space;}&space;\\&space;{&space;x&space;}_{&space;2&space;}&space;\\&space;{&space;x&space;}_{&space;3&space;}&space;\end{pmatrix})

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