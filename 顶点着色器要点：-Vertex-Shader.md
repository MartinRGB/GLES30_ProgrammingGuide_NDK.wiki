### 构建顶点着色器的一些要点

#### 顶点着色器内建特殊变量

`gl_VertexID` 保存顶点的整数索引

`gl_InstanceID` 实例化绘图中，图元的实例编号

`gl_Position` 输出顶点位置的裁剪坐标

`gl_PointSize` 点的像素尺寸

其中唯一可用的内建 unifrom 状态是窗口坐标中的深度范围，由 `gl_DepthRange` 给出

```
struct gl_DepthRangeParameters
{

}