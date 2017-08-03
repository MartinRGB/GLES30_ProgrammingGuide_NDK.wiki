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

**镜面反射-BlinnPhong**

![](http://upload-images.jianshu.io/upload_images/2841821-a0fa2844bb0c2c8d.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

镜面反射光照颜色 = pow(dot(H, N), 光照颜色)

**平行光-Directional Light**: 参考 8.2.2

方向光，也叫平行光，是一个距离被照明物体无限远的光源，比如太阳光。由于距离物体无限远，所以方向光的光线都是平行的，照明方向向量是一个常量，不需要逐顶点计算。



