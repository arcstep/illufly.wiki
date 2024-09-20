## illufly中组件类型

## Runnable 实例构建

```mermaid
graph LR
    INPUT((用户输入))
    I((文档导入))
    E(向量模型)
    V(向量库)
    P(提示语模板)
    History((静态对话))
    T(工具)
    Chat(对话模型)
    Team(多智能体协作)
    task[[task]]
    memory[[memory]]
    tools[[tools]]
    knowledge[[knowledge]]
    runnables[[runnables]]

    I -->|被..嵌入| E -->|入库到| V ==>|召回| knowledge --> Chat
    knowledge ==>|动态填充| memory
    tools --> Chat
    Chat ==>|回调| tools ==>|执行| T ==>|反馈| Chat
    P ==>|动态构造| memory ==> Chat
    INPUT ==>|填充到| task --> Chat
    task ==>|映射到| P
    task ==>|检索| V
    History -->|静态填充| memory
    Chat -->|作为..成员| runnables --> Team

```