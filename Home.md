Welcome to the BigBang wiki!

BigBang 主要采用 _objc_msgForward 和 _objc_msgForward_stret的消息转发机制

```objc

1、遍历类的所有方法，给所有方法添加副本BigBang_；

2、设置副本的方法的IMP为原来方法的IMP;

3、然后把原来方法的IMP替换成_objc_msgForward；

4、给类添加消息重定向方法forwardInvocation:；

5、最后在forwardInvocation:方法里的IMP中实现原方法的调用；

```