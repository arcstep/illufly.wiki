## illufly中组件类型

## Runnable 实例构建

```mermaid
graph LR
    INPUT((用户输入))
    D((本地资料))
    I(导入器)
    E(向量模型)
    V(向量库)
    P(提示语模板)
    History((静态对话))
    T(工具)
    Chat(对话模型)
    Team(多智能体协作)
    memory[[memory]]
    tools[[tools]]
    knowledge[[knowledge]]
    runnables[[runnables]]

    D -->|被..加载| I -->|被..嵌入| E -->|入库到| V -->|作为..知识| knowledge --> Chat
    T --> |作为..工具| tools --> Chat
    INPUT -->|填充到| P -->|动态构造| memory --> Chat
    History -->|静态填充| memory
    Chat -->|作为..成员| runnables --> Team

```