### 后处理

一般结合 FBO 和 Shader，处理上一般处理的 Pass。

一般来说，Post Process 有以下经典模式：

1.将场景渲染到屏幕外 FBO 中

2.将 FBO 绑定一个来源，在屏幕上渲染

3.执行 FragmentShader，在屏幕范围内进行过滤

#### 模糊

[14_5_2_step_blur](http://shaderfrog.com/app/view/1669)

偏移 4 次取平均

```glsl
void main(void)
{
   vec4 sample0,
        sample1,
        sample2,
        sample3;
   float fStep = u_blurStep / 100.0;
   sample0 = texture2D ( renderTexture, 
                         vec2 ( v_texCoord.x - fStep, v_texCoord.y - fStep ) );
   sample1 = texture2D ( renderTexture, 
                         vec2 ( v_texCoord.x + fStep, v_texCoord.y + fStep ) );
   sample2 = texture2D ( renderTexture, 
                         vec2 ( v_texCoord.x + fStep, v_texCoord.y - fStep ) );
   sample3 = texture2D ( renderTexture, 
                         vec2 ( v_texCoord.x - fStep, v_texCoord.y + fStep) );
   outColor = (sample0 + sample1 + sample2 + sample3) / 4.0;
}	
```

#### 眩光

较暗的表面生成比较明亮的光线，处理步骤如下供参考：

1.清除屏幕外渲染目标 rt0 绘制黑色物体

2.模糊步长 1.0 将屏幕外渲染目标 rt0 模糊到另一个渲染目标 rt1

3.模糊步长 1.0 将 rt1 模糊到 rt0

4.将对象渲染到后台缓冲区

5.将加光照的渲染目标与后台缓冲区混合

#### 投影纹理

[14_6_3_ProjectiveSpotlight](http://shaderfrog.com/app/view/1671)

使用投影纹理，可以提供更高的性能。

1.读取投影纹理:

`textureProj`

通俗来讲，使用投影纹理是使用 3D 纹理坐标在 2D 纹理图形中查找，(s,t) 除以 r 坐标，使用 (s/r,t/r) 读取纹素。


