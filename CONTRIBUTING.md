# 为 Trae Agent 做贡献

感谢你有兴趣为 Trae Agent 做贡献！我们欢迎社区的各种形式的贡献。

## 贡献方式

你可以通过多种方式为 Trae Agent 做贡献：

- **代码贡献**：添加新功能、修复 bug 或提升性能
- **文档**：改进 README、添加代码注释或创建示例
- **Bug 报告**：通过 issue 提交详细的 bug 报告
- **功能请求**：建议新功能或改进
- **代码审查**：审查其他贡献者的 pull request
- **社区支持**：在讨论区和 issue 中帮助他人

## 开发环境搭建

1. Fork 本仓库
2. 克隆你的 fork：

   ```bash
   git clone https://github.com/bytedance/trae-agent.git
   cd trae-agent
   ```

3. 搭建你的开发环境：

   ```bash
   make install-dev
   make pre-commit-install
   ```

## 运行测试

```bash
make test
```

## 开发流程

1. 创建新分支：

   ```bash
   git checkout -b feature/amazing-feature
   ```

2. 按照我们的编码规范进行修改：
   - 编写清晰、有文档说明的代码
   - 遵循 PEP 8 风格指南
   - 为新功能添加测试
   - 根据需要更新文档
   - 保持类型提示（type hints），并尽可能添加类型检查

3. 提交你的修改：

   ```bash
   git commit -m 'Add some amazing feature'
   ```

4. 推送到你的 fork：

   ```bash
   git push origin feature/amazing-feature
   ```

5. 发起 Pull Request

## Pull Request 规范

- 完整填写 pull request 模板
- 为新功能包含测试
- 根据需要更新文档
- 确保所有测试通过且没有 lint 错误
- 让 pull request 聚焦于单一功能或修复
- 引用任何相关的 issue

## 代码风格

- 遵循 PEP 8 指南
- 尽可能使用类型提示
- 编写描述性的 docstring
- 保持函数和方法职责单一、聚焦
- 为复杂逻辑添加注释
- Python 版本要求：>= 3.12

## 社区准则

- 保持尊重与包容
- 遵守我们的行为准则（code of conduct）
- 帮助他人学习与成长
- 给予建设性的反馈
- 专注于改进项目

## 需要帮助？

如果你在任何方面需要帮助：

- 查看已有的 issue 和讨论
- 加入我们的社区频道
- 在讨论区提问

## 许可证

通过为 Trae Agent 做贡献，你同意你的贡献将按 MIT 许可证授权。

感谢你为让 Trae Agent 变得更好所做的贡献！
