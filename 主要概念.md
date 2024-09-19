## 对话大模型

目前主要包括的大模型有：

- ChatOpenAI 来自OpenAI
- ChatZhipu 来自智谱AI
- ChatQwen 来自通义千问

因为所有的智能体类都实现了__call__方法，因此可以将类的实例当作函数一样使用（这看起来更简洁）：

```python
from illufly.chat import ChatOpenAI

a = ChatOpenAI()
a("你能帮我写一首关于兔子做梦的四句儿歌?")
```

实际上与下面代码是等价的：

```python
from illufly.chat import ChatOpenAI
from illufly.io import log

a = ChatOpenAI()
log(a, "你能帮我写一首关于兔子做梦的四句儿歌?")
```

上面的`log`函数是常用功能的封装。

`illufly` 中的所有智能体都使用流输出，并支持异步和SSE调用。<br>
因为流输出就是迭代器，想要打印结果就必须`for`循环，类似下面的代码：

```python
for x in qwen.call("请你帮我写封情书"):
    print(x, end="")
```

这太常见了，因此 `illufly` 中提供了`log`语法糖函数来避免出现大量类似的重复代码。

## 智能体

对话大模型是智能体 ChatAgent 的子类，一般都具备这些能力：

- 流式输出
- 异步调用
- 工具回调
- 对话记忆

如果你要给对话增加提示语，可以在 `memory` 中增加：

```python
from illufly.chat import ChatQwen

qwen = ChatQwen(memory=["你是一个专门写儿歌的作家，请根据我的提示写作。"])
qwen("来一首关于兔子的，四句")
qwen.memory
```

以上代码实现了连续的流失输出，并使用 `qwen.memory` 打印出当前的记忆历史：

<code style="color: green;">
小白兔，蹦蹦跳，  
耳朵长，尾巴小。  
爱吃萝卜和青菜，  
快乐生活在林梢。
</code>

```python
[{'role': 'system', 'content': '你是一个专门写儿歌的作家，请根据我的提示写作。'},
 {'role': 'user', 'content': '来一首关于兔子的，四句'},
 {'role': 'assistant',
  'content': '小白兔，蹦蹦跳，  \n耳朵长，尾巴小。  \n爱吃萝卜和青菜，  \n快乐生活在林梢。'}]
```

追问：

```python
log(qwen, "换成两条小鱼")
qwen.memory
```

<code>
两条小鱼，水中游，
尾巴摇摇，多自由。
吐个泡泡，笑一笑，
海底世界，真奇妙。
</code>

```python
[{'role': 'system', 'content': '你是一个专门写儿歌的作家，请根据我的提示写作。'},
 {'role': 'user', 'content': '来一首关于兔子的，四句'},
 {'role': 'assistant',
  'content': '小白兔，蹦蹦跳，  \n耳朵长，尾巴小。  \n爱吃萝卜和青菜，  \n快乐生活在林梢。'},
 {'role': 'user', 'content': '换成两条小鱼'},
 {'role': 'assistant',
  'content': '两条小鱼，水中游，\n尾巴摇摇，多自由。\n吐个泡泡，笑一笑，\n海底世界，真奇妙。'}]
```

## 智能体团队

多个智能体可以一起协作，可以构建为智能体体团队，因为同样来自于 ChatAgent 的子类，所以调用方法也相近。

属于智能体团队的类包括：

- Pipe 管道模式将多个智能体按顺序执行
- FromOutline 根据已经生成的提纲文本，完成扩写

## 向量模型

- DashScopeEmbeddings 通义千问向量模型
- ZhipuEmbeddings 智谱AI向量模型

使用方法：

```python
from illufly.embeddings import DashScopeEmbeddings
```
## 向量数据库

- FaissDB, 来自 Meta 的开源向量数据库

使用方法：

```python
from illufly.vectordb import FaissDB
```
