# 工具（Tools）

Trae Agent 为软件工程任务提供了五个内置工具：

## str_replace_based_edit_tool

带持久化状态的文件与目录操作工具。

**操作：**
- `view` - 显示带行号的文件内容，或列出最多 2 层深的目录内容
- `create` - 创建新文件（若文件已存在则失败）
- `str_replace` - 替换文件中完全匹配的字符串（必须唯一）
- `insert` - 在指定行号后插入文本

**关键特性：**
- 需要绝对路径（例如 `/repo/file.py`）
- 字符串替换必须完全匹配，包括空白字符
- 支持对大文件按行范围查看

## bash

在持久化会话中执行 shell 命令。

**特性：**
- 命令在维护状态的共享 bash 会话中运行
- 每条命令 120 秒超时
- 支持重启会话
- 支持后台进程

**使用说明：**
- 使用 `restart: true` 重置会话
- 避免输出过多的命令
- 长时间运行的命令应使用 `&` 在后台执行

## sequential_thinking

用于复杂分析的结构化问题求解工具。

**能力：**
- 将问题拆解为顺序思考步骤
- 修订并基于先前的思考进行分支
- 动态调整所需的思考数量
- 跟踪思考历史与备选方案
- 生成并验证解决方案假设

**参数：**
- `thought` - 当前思考步骤
- `thought_number` / `total_thoughts` - 进度跟踪
- `next_thought_needed` - 是否继续思考的标志
- `is_revision` / `revises_thought` - 修订跟踪
- `branch_from_thought` / `branch_id` - 备选探索

## task_done

在满足验证要求的情况下标记任务完成。

**用途：**
- 将任务标记为成功完成
- 只能在适当验证后调用
- 鼓励编写测试/复现脚本

**输出：**
- 简单的 "Task done." 消息
- 无需参数

## json_edit_tool

使用 JSONPath 表达式精确编辑 JSON 文件。

**操作：**
- `view` - 显示整个文件或特定 JSONPath 处的内容
- `set` - 更新指定路径上的现有值
- `add` - 向对象添加新属性或向数组追加元素
- `remove` - 删除指定路径上的元素

**JSONPath 示例：**
- `$.users[0].name` - 第一个用户的名字
- `$.config.database.host` - 嵌套对象属性
- `$.items[*].price` - 所有商品的价格
- `$..key` - 递归搜索 key

**特性：**
- 校验 JSON 语法与结构
- 通过 pretty printing 选项保留格式
- 为无效操作提供详细的错误信息
