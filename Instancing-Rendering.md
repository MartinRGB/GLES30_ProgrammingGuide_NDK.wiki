### 实例化渲染

高效绘制方法，一次 API 调用 多次渲染不同属性的 一个对象，降低了 API 调用的 CPU 处理开销。

`glDrawArraysInstanced(mode,first,count,instanceCount)`

`glDrawElementsinstanced(mode,count,type,const GLvoid *indices,GLsizei instanceCount)`