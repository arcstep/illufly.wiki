## 实例示范

下面就是一个完整的大模型接入示例，整个代码仅有50行左右。

```python
from typing import Union, List, Optional, Dict, Any
from illufly.io import TextBlock
from illufly.types import ChatAgent

import os
import json

class ChatZhipu(ChatAgent):
    def __init__(self, model: str=None, **kwargs):
        super().__init__(**kwargs)
        self.default_call_args = {"model": model or "glm-4-flash"}
        self.model_args = {"api_key": kwargs.get("api_key", os.getenv("ZHIPUAI_API_KEY"))}
        self.client = ZhipuAI(**self.model_args)

    def generate(
        self,
        messages: List[dict],
        *args,
        **kwargs
    ):
        from zhipuai import ZhipuAI

        _kwargs = {"stream": True, **self.default_call_args}        
        tools_desc = self.get_tools_desc(kwargs.pop('tools', []))
        _kwargs.update({
            "messages": messages,
            "tools": tools_desc,
            **kwargs
        })

        completion = self.client.chat.completions.create(**_kwargs)

        for response in completion:
            if response.choices:
                ai_output = response.choices[0].delta
                if ai_output.tool_calls:
                    for func in ai_output.tool_calls:
                        func_json = {
                            "index": func.index or 0,
                            "id": func.id or "",
                            "type": func.type or "function",
                            "function": {
                                "name": func.function.name or "",
                                "arguments": func.function.arguments or ""
                            }
                        }
                        yield TextBlock("tools_call_chunk", json.dumps(func_json, ensure_ascii=False))
                else:
                    content = ai_output.content
                    if content:
                        yield TextBlock("chunk", content)

```