# ContractGuardian · 智能合同审核 Agent

基于长链推理与多 Agent 协作的合同风险审计平台。

## 功能

- 多 Agent 协作：文档解析 Agent → 风险推理 Agent → 报告生成 Agent
- 长链推理：逐层分析法律与商业风险
- 结构化报告：输出包含影响分析和修改建议的报告

## 使用

1. 安装依赖：`pip install -r requirements.txt`
2. 配置 API Key：复制 `.env.example` 为 `.env`，填入你的 OpenAI API Key
3. 运行：`streamlit run app.py`
4. 上传合同文件，开始审核

## 文件说明

- `app.py`：主程序
- `agents.py`：三个 Agent 的实现
- `config.py`：配置管理