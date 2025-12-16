## 1. 设立目标 Weekend project(cgrad, micrograd but in C)(shout out to Andrej)
（本次工作要完成什么？一句话纲领）
- 

### 预期成果
-  Make a workable autograd library and make some tests

---

## 2. 建立框架（Outline / Architecture）
（整体结构、模块、流程图、接口、关键抽象）

> engine
>> Value (struct) -> data, grad, backward function, prev_child_node, operands 
>>> add 
>>> mul 
>>> pow 
>>> relu
>>> neg  
>>> radd 
>>> sub 
>>> rsub 
>>> rmul 
>>> truediv 
>>> rtruediv
>>>> backward
>>> print()

> cgrad(nn)
>> module
>> Neuron 
>> Layer 
>> MLP

---

## 3. 框架构建过程中的问题 & 关键细节
（设计阶段遇到的坑、限制、冲突、注意事项）
- Issue：compuational graph goes wrong 
- Detail：需要对每个操作运算都进行独立的backward, 不然computational graph will goes wrong
- Risk：memory allocation

---

## 4. 解决框架问题（Decision Log）
（怎么解决的？为什么这么做？为什么不用其他方案？）
- 问题：结果错误，设计运算符和backward操作的时候没考虑仔细，计算依赖出现问题
- 决策：
- 理由（Trade-offs）：

---

## 5. 实现（Implementation Log）
### 过程记录
（按照时间或步骤记录实现过程）
- 
-  write engine.h file(construct the Value struct and provide APIs)
-  implement the APis 
- create a test found result wrong
- debug(found it's weird)

### 难点 & 解决方案
- 难点：
- 解法：

### 关键细节（避免未来踩坑）
- 
