### 切线空间

Explan 1:

Generally speaking, a Normal vector represents the direction pointing directly "out" from a surface, meaning it is orthogonal (at 90 degree angles to) any vector which is coplanar with (in the case of a flat surface) or tangent to (in the case of a non-flat surface) the surface at a given point.

A Tangent vector is typically regarded as one vector that exists within the surface's plane (for a flat surface) or which lies tangent to a reference point on a curved surface (ie. if a flat plane were constructed with the same normal from the reference point, the tangent vector would be coplanar with that plane).

The concept of a Binormal vector is a bit more complex; in computer graphics, it generally refers to a Bitangent vector (reference here), which is effectively the "other" tangent vector for the surface, which is orthogonal to both the Normal vector and the chosen Tangent vector.
![](https://i.stack.imgur.com/tAQNN.png)
![](https://i.stack.imgur.com/i3jRFm.png)



[How to calculate Tangent and Binormal?](https://stackoverflow.com/questions/5255806/how-to-calculate-tangent-and-binormal)

[How to calculate Tangent, Binormal, Normal vectors? Thanks!](https://www.gamedev.net/forums/topic/571707-how-to-calculate-tangent-binormal-normal-vectors-thanks/)

[Simple Bumpmapping](http://www.paulsprojects.net/tutorials/simplebump/simplebump.html)

[how to get tangent of vertex normal?](https://www.opengl.org/discussion_boards/showthread.php/199229-how-to-get-tangent-of-vertex-normal)

Explain 2:

First, the tangent and bitangent both need to be perpendicular to the normal. Second, they define the interpretation of the values in the normal map, so their rotations about the normal need to be correct. Which usually means that they should be the partial derivatives of the surface with respect to texture coordinates, i.e. T=∂v/∂s, B=∂v/∂t, with N=T×B.

To find T and B, start with
T' = ∂v/∂s = ∂v/∂b*∂b/∂s + ∂v/∂c*∂c/∂s
B' = ∂v/∂t = ∂v/∂b*∂b/∂t + ∂v/∂c*∂c/∂t

If the vertex coordinates are va, vb and vc, with va being the vertex corresponding to N, then
∂v/∂b = vb - va
∂v/∂c = vc - va

For the texture coordinates, construct the matrix
[sb-sa sc-sa]
[tb-ta tc-ta]

and invert it, to get
[∂b/∂s ∂b/∂t]
[∂c/∂s ∂c/∂t]

which can then be used to calculate B' or T'.

At this point, B', T' and N probably won't be perpendicular, so calculate T=B'×N and B=N×T.