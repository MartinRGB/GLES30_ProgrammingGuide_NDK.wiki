### 环境贴图

#### 简单纹理环境贴图

![](https://upload.wikimedia.org/wikipedia/commons/6/67/Cube_mapped_reflection_example.jpg)

通过使用 `reflect` 内置函数，输入 `眼睛|摄像机的向量` 和 `法向量`，生成 `反射向量`，然后使用这个向量在2D纹理中进行索引。

球面纹理坐标：Sphere Mapping

```glsl
vec2 sphere_map(vec3 position,vec3 normal){
    vec3 reflection = reflect(position,normal);
    float m = 2.0 * sqrt(reflection.x * reflection.x + reflection.y * reflection.y+
                   (reflection.z + 1.0) *  (reflection.z + 1.0));
    return vec2((reflection.x/m+0.5),(reflection.y/m+0.5));
}
 
```

立方体图纹理坐标： Cube Mapping

```glsl
vec2 cube_map(vec3 position,vec3 normal){
    vec3 reflection = reflect(position,normal);
    return reflection.xy;
}
```