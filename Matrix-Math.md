# Perspective Transform is Homography Matrix

## SIMD Framework
Using [Apple built-in Swift SIMD Framework](https://developer.apple.com/library/content/releasenotes/General/iOS90APIDiffs/Swift/simd.html). See more on [Single Instruction Multiple Data (SIMD)](https://en.wikipedia.org/wiki/SIMD).

We can take advantage of the matrix calculations that framework offers. To calculate transformation we perform one multiplication and one inverse operations. SIMD can parallelize execution of those operations on multiple CPU cores. Result matrix can be calculated as fast as single devision and multiplication.

## Homography Matrix

By definition H is homography matrix when  **x' = H x**

<p align="center"><a href="https://tinyurl.com/y7h3abpe">
<img alt="Homography Matrix" src="https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/daum-equations/0.homography_definition.png" width="40%"/>
</a>
</p>

For а set of basis vectors, we can represent H as:

```
H = M(x')/M(x) = M' * M⁻¹
```

Then all we have to do is to find `M` that transforms perspective to base vectors coordinates.

### Matrix calculation

Determine a homography H given 4 point correspondences. One way to express M matrix is in terms of base vectors:

```
(1,0,0)
(0,1,0)
(0,0,1)
(1,1,1)
``` 

For given 4 points we can define base vector based on first 3 points:

<p align="center"><a href="https://tinyurl.com/y9lqbk7p">
<img alt="Base Vector" align="center" src="https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/daum-equations/1.base_vectors_matrix.png" height=200/><a>
</p>

And scale them so that 4th points maps to (1,1,1) point:

<p align="center"><a href="https://tinyurl.com/ya3yueja">
<img alt="Base Vector Equation" align="center" src="https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/daum-equations/1.1.base_vectors_equation.png" height=200/><a>
</p>


Then one of the solutions can be calculated as: 

<p align="center"><a href="https://tinyurl.com/y8taup2f">
<img alt="Base Vector" src="https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/daum-equations/2.solution_matrix.png" height=200/>
<a></p>

giving us M as

<p align="center"><a href="https://www.codecogs.com/eqnedit.php?latex=\\&space;M=B\times&space;S">
<img alt="Base Vector" src="https://raw.githubusercontent.com/wiki/paulz/PerspectiveTransform/images/daum-equations/3.basis_vectors_to_points_map.png" height=100/>
<a></p>