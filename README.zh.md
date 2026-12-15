# 灵枢 × DeepSeek Harness

[English](README.md) | 中文

在 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）里用一把钥匙调用[灵枢](https://ai.lingapp.io)的全部模型，包括主打编程 Agent 的 **DeepSeek V4.1 Flash 1214 去审查版**。

| 模型 ID | 名称 |
|---|---|
| `deepseek-v4.1-flash-uncensored` | DeepSeek V4.1 Flash 1214 去审查版 |
| `glm-5.3-flash-uncensored` | GLM 5.3 Flash 去审查版 |
| `glm-5.3-uncensored` | GLM 5.3 去审查版 |
| `kimi-k3.1-pro-uncensored` | Kimi K3.1 Pro 去审查版 |
| `qwen4-35b-uncensored` | Qwen4 35B 去审查版 |
| `deepseek-v4.1-flash` | DeepSeek V4.1 Flash 原版 |
| `glm-5.3-flash` | GLM 5.3 Flash 原版 |
| `kimi-k3.1-pro` | Kimi K3.1 Pro 原版 |
| `minimax-m3.1-flash` | MiniMax M3.1 Flash |
| `lingshu-ergo` | Ergo 1.0 Cyber |

价格见 [ai.lingapp.io/pricing](https://ai.lingapp.io/pricing)，按量付费，没有月费。

## 安装

1. 拿钥匙：在 [ai.lingapp.io](https://ai.lingapp.io/register.html) 注册、充值，在控制台建一把 API 密钥。
2. 装插件：

   ```sh
   dsh plugin --profile web add github:lingworld-lingshu/dsh-plugin-lingshu
   ```

3. 把钥匙交给 dsh，二选一：
   - 打开 **设置 → 模型 → Lingshu 灵枢**，粘贴密钥；或者
   - 启动 dsh 前设置环境变量 `LINGSHU_API_KEY`。
4. 重启 `dsh web`，在模型选择框里选灵枢的模型。

## 说明

- DeepSeek V4.1 Flash 1214 在带工具的请求里（编程 Agent 就是这样）会先思考再动手，思考也算输出 tokens。
- 卸载：`dsh plugin --profile web remove dsh-plugin-lingshu`。
- 有问题找 Telegram [@lingshijie01](https://t.me/lingshijie01) 或 support@lingapp.io。

## 许可

MIT
