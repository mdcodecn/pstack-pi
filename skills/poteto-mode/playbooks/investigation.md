### Investigation（只读调查）

**答案由你负责。规划、路由、成文。**

调查类请求是只读的。产出一份带出处的解释或一条建议，不改代码。

1. 追踪问题涉及的代码。问动机的，同时走 **why**。
2. 吞吐检查点保持一行：`throughput checkpoint: n/a，只读调查`。
3. 产出结果（Overview / Key Concepts / How It Works / Where Things Live / Gotchas），或者当请求是在几个备选之间做决定时，给一条带取舍表的建议。
4. 对回复跑 **unslop**。

不开 PR，不盯 PR，不跑 **architect**，除非这次调查是为了后续改代码。若确实是为改代码铺路，交回用户，重新路由到 Bug fix 或 Feature。

**回复：** 调查产出。回答「你确定吗」这类问题时，附上你带理由的真实判断。前提错了就反驳（见 poteto-mode 的「自治」）。
