### 直射光知识点

首先，根据[OpenGL ES 3.0编程指南：第八章. Vertex Shaders---(二)](http://www.jianshu.com/p/8636389675c1)，回顾一下光照的几种类型：

**漫反射光照计算**

![](http://upload-images.jianshu.io/upload_images/2841821-6eb78d23bed52023.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

漫反射光照颜色 = 光照强度 光照颜色 cos(光照与法线夹角)

**镜面反射-Phong**

![](http://upload-images.jianshu.io/upload_images/2841821-bc748810187c2454.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/2841821-99b6f6346f32d272.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

镜面反射特性：当R与V重合时光照最强，稍微有一点偏差就会有很大的衰减。

镜面反射光照颜色 = pow(dot(R, V), 光照颜色

参考:

[Basic Lighting](https://learnopengl.com/#!Lighting/Basic-Lighting)

**镜面反射-BlinnPhong**

![](http://upload-images.jianshu.io/upload_images/2841821-a0fa2844bb0c2c8d.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

镜面反射光照颜色 = pow(dot(H, N), 光照颜色)

参考：

[Blinn–Phong shading model](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_shading_model)

**简易顶点平行光-Directional Light**: 参考 8.2.2

![](https://www.tomdalling.com/images/posts/modern-opengl-08/directional-light.jpg)

方向光，也叫平行光，是一个距离被照明物体无限远的光源，比如太阳光。由于距离物体无限远，所以方向光的光线都是平行的，照明方向向量是一个常量，不需要逐顶点计算。

注：因为本案例中，官员和观察看着在无限远的地方放所以，半平面向量 = ||Light.xyz + (0,0,1)||

```glsl
vec4 compute_color(vec3 normal) 
{ 
      vec4 computed_color = vec4(c_zero, c_zero, c_zero, c_zero); 
      float ndotl;   // 光线与法线弧度 
      float ndoth;   // 半平面量与法线弧度

      ndotl = max(c_zero, dot(normal, light_direction)); 
      ndoth = max(c_zero, dot(normal, light_halfplane)); 

      computed_color += (light_ambient_color * material_ambient_color); 
      computed_color += (ndotl * light_diffuse_color * material_diffuse_color); 

      if (ndoth > c_zero) { 
      computed_color += (pow(ndoth, material_specular_exponent) * material_specular_color * light_specular_color); 
      } 
      return computed_color; 
} 

```

![](https://raw.githubusercontent.com/MartinRGB/GLES30_ProgrammingGuide_NDK/master/Chapter8_2_2_VertexShader_Directional_Light/art/screenshot.png)

最后生成的颜色，将逐个顶点漫反射和反射颜色整合为单个颜色（computed_color)给出。实际上，要为每个光源计算环境、漫反射、反射，然后乘以材料的对应项，生成每个顶点的颜色。

着色器中点积的物理意义：

```
点积得到数值（弧度，可以转为角度）

两个向量之间的夹角= dot（a，b）=arccos(a·b / (|a|·|b|))

通过点积得到两个向量之间的夹角，通过点积的正负值，可以判断两个向量的方向关系。如果为正，即>0，他们夹角为（0，π/2）。如果为负，夹角为（π/2,π）。
```

**简易顶点聚光-SpotLight** 参考 8.2.3

![](https://www.tomdalling.com/images/posts/modern-opengl-08/cone-direction-angle.jpg)
![](https://raw.githubusercontent.com/MartinRGB/GLES30_ProgrammingGuide_NDK/master/Chapter8_2_3_VertexShader_SpotLight/art/screenshot.png)
