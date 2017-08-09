### 阴影贴图

![](https://raw.githubusercontent.com/MartinRGB/GLES30_ProgrammingGuide_NDK/master/Chapter14_10_ShadowMapping/art/screen.gif)

通过使用深度纹理，以两遍算法渲染阴影。

1.第一遍渲染中，从光源角度出发渲染场景，将片段深度值记录在 纹理 FBO 中。

2.第二遍渲染中，从眼睛位置出发渲染场景，在 Frag 中通过 `textureProj-采样深度纹理` 执行 `深度测试`，确定片段是否在阴影中

整体使用渐进过滤方式采样深度纹理，形成软件阴影。

#### 首先解释正交投影和透视投影的区别

Ortho:

![](https://github.com/MartinRGB/GLES30_ProgrammingGuide_NDK/blob/master/art/ortho.jpeg?raw=true)

Perspective:

![](https://github.com/MartinRGB/GLES30_ProgrammingGuide_NDK/blob/master/art/perspective.jpeg?raw=true)
