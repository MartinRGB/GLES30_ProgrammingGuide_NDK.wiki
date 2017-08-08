### 同步对象

让 GPU 在 某个操作执行完之前先等待，然后将更多命令送入执行队列。

### 变换反馈

变换反馈允许顶点着色器的输出保存在 VBO 中，可以做到，一个 VBO 准备生成，另外一个 VBO 区域绘制，需要 2 组着色器

### 粒子系统中国年的综合运用

这个案例中的构思是：分配两个 VBO 保存粒子数据，算法在两个 VBO 中切换，步骤如下：

1.每一 frame 中，选择某一个 VBO 作为输入，绑定为 GL_ARRAY_BUFFER，输出绑定为 GL_TRANSFORM_FEEDBACK_BUFFER。

2.启用 GL_RASTERIZER_DISCARD,不绘制片段

3.顶点着色器生成新粒子到 变换反馈 VBO 中，将现有粒子原封不动复制到其中。

4.禁用 GL_RASTERIZER_DISCARD，开始绘制

5.粒子渲染到 FBO

6.下一帧中国年，I/O VBO 进行交换。

