# Lingshu for DeepSeek Harness

English | [中文](README.zh.md)

Use [Lingshu](https://ai.lingapp.io) models in [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) with one API key, including **DeepSeek V4.1 Flash 1214 Uncensored**, built for coding agents.

| Model ID | Name |
|---|---|
| `deepseek-v4.1-flash-uncensored` | DeepSeek V4.1 Flash 1214 Uncensored |
| `glm-5.3-flash-uncensored` | GLM 5.3 Flash Uncensored |
| `glm-5.3-uncensored` | GLM 5.3 Uncensored |
| `kimi-k3.1-pro-uncensored` | Kimi K3.1 Pro Uncensored |
| `qwen4-35b-uncensored` | Qwen4 35B Uncensored |
| `deepseek-v4.1-flash` | DeepSeek V4.1 Flash |
| `glm-5.3-flash` | GLM 5.3 Flash |
| `kimi-k3.1-pro` | Kimi K3.1 Pro |
| `minimax-m3.1-flash` | MiniMax M3.1 Flash |
| `lingshu-ergo` | Ergo 1.0 Cyber |

Prices: [ai.lingapp.io/pricing](https://ai.lingapp.io/en/pricing). Pay as you go, no monthly fee.

## Install

1. Get an API key: sign up at [ai.lingapp.io](https://ai.lingapp.io/register.html), top up, and create a key in the console.
2. Install the plugin:

   ```sh
   dsh plugin --profile web add github:lingworld-lingshu/dsh-plugin-lingshu
   ```

3. Give dsh your key, either way:
   - Open **Settings → Models → Lingshu 灵枢** and paste the key, or
   - set the environment variable `LINGSHU_API_KEY` before starting dsh.
4. Restart `dsh web` and pick a Lingshu model in the model picker.

## Notes

- DeepSeek V4.1 Flash 1214 thinks before acting when the request includes tools, which is how coding agents work. Thinking counts as output tokens.
- Remove with `dsh plugin --profile web remove dsh-plugin-lingshu`.
- Questions: Telegram [@lingshijie01](https://t.me/lingshijie01) or support@lingapp.io.

## License

MIT
