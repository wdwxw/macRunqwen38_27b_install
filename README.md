# Qwen3.8-27B Mac 部署命令清单

适用设备：Apple Silicon Mac（M1～M5），统一内存 24GB 及以上。  
默认方案：Qwen3.8-27B MLX 4-bit，24GB Mac 从 8K 上下文开始。  
执行方式：按顺序复制每个代码块。

## 1. 检查 Mac

```bash
uname -m
system_profiler SPHardwareDataType
df -h .
```

`uname -m` 应输出：

```text
arm64
```

## 2. 检查 Homebrew

```bash
brew --version
```

如果提示找不到 `brew`，先安装 Homebrew：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
brew --version
```

如果 Homebrew 安装器显示的 Shell 配置命令与上面不同，以安装器最后输出的命令为准。

## 3. 安装 uv

```bash
brew update
brew install uv
uv --version
```

## 4. 创建部署目录和 Python 环境

```bash
mkdir -p qwen38-local/models
cd qwen38-local

uv venv --python 3.12 .venv
source .venv/bin/activate
```

## 5. 安装推理和下载工具

```bash
uv pip install -U huggingface_hub mlx-dspark

hf --help
mlx-dspark --help
```

## 6. 设置 4-bit 模型路径

24GB、32GB、36GB、48GB、64GB Mac 均可先走这条路线：

```bash
MODEL_REPO="mlx-community/Qwen3.8-27B-4bit"
MODEL_DIR="$PWD/models/Qwen3.8-27B-4bit"
```

## 7. 下载模型

```bash
hf download "$MODEL_REPO" \
  --local-dir "$MODEL_DIR"
```

检查模型目录：

```bash
du -sh "$MODEL_DIR"
find "$MODEL_DIR" -maxdepth 1 -type f | sort
```

## 8. 跑基础速度

```bash
mlx-dspark generate \
  --model "$MODEL_DIR" \
  --mode baseline \
  --prompt "请用 Python 实现一个支持过期时间和 LRU 淘汰的线程安全缓存，先解释设计，再给出完整代码和测试。" \
  --max-new-tokens 600
```

记录输出中的：

```text
Prefill tok/s
TTFT
Generation tok/s
Peak memory
```

## 9. 测试 DFlash 2

首次执行会下载匹配的草稿模型：

```bash
mlx-dspark benchmark \
  --model "$MODEL_DIR" \
  --modes dflash \
  --caps auto \
  --trials 3
```

## 10. 用相同 Prompt 测试自动加速

```bash
mlx-dspark generate \
  --model "$MODEL_DIR" \
  --mode auto \
  --prompt "请用 Python 实现一个支持过期时间和 LRU 淘汰的线程安全缓存，先解释设计，再给出完整代码和测试。" \
  --max-new-tokens 600
```

## 11. 启动本地 API

### 24GB Mac：8K 上下文

```bash
mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 8192
```

### 32GB 及以上：16K 上下文

如果上一步服务仍在运行，先按 `Control + C` 停止，再执行：

```bash
mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 16384
```

稳定后可把 `16384` 改成 `32768` 再测试。

## 12. 检查服务

保持服务终端运行，另外打开一个终端：

```bash
curl http://127.0.0.1:8080/health
```

```bash
curl http://127.0.0.1:8080/v1/models
```

## 13. 调用 OpenAI 兼容接口

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3.8-27B-4bit",
    "messages": [
      {
        "role": "user",
        "content": "用三句话解释什么是统一内存。"
      }
    ],
    "max_tokens": 200
  }'
```

客户端配置：

```text
OpenAI Base URL：http://127.0.0.1:8080/v1
API Key：任意非空字符串
Model：使用 /v1/models 返回的模型 ID
```

## 14. Anthropic 兼容接口

```text
Anthropic Base URL：http://127.0.0.1:8080
Messages API：http://127.0.0.1:8080/v1/messages
API Key：任意非空字符串
```

## 15. 降低思考深度

先按 `Control + C` 停止现有服务，再执行：

```bash
mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 8192 \
  --reasoning-effort low
```

## 16. 关闭思考模式

```bash
mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 8192 \
  --no-thinking
```

## 17. 48GB/64GB Mac 改用 8-bit

先停止当前服务，然后执行：

```bash
MODEL_REPO="mlx-community/Qwen3.8-27B-8bit"
MODEL_DIR="$PWD/models/Qwen3.8-27B-8bit"

hf download "$MODEL_REPO" \
  --local-dir "$MODEL_DIR"
```

跑基础速度：

```bash
mlx-dspark generate \
  --model "$MODEL_DIR" \
  --mode baseline \
  --prompt "请用 Python 实现一个支持过期时间和 LRU 淘汰的线程安全缓存，先解释设计，再给出完整代码和测试。" \
  --max-new-tokens 600
```

跑 DFlash 2 benchmark：

```bash
mlx-dspark benchmark \
  --model "$MODEL_DIR" \
  --modes dflash \
  --caps auto \
  --trials 3
```

启动服务：

```bash
mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 32768
```

## 18. 第二天重新启动

4-bit：

```bash
cd qwen38-local
source .venv/bin/activate

MODEL_DIR="$PWD/models/Qwen3.8-27B-4bit"

mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 8192
```

8-bit：

```bash
cd qwen38-local
source .venv/bin/activate

MODEL_DIR="$PWD/models/Qwen3.8-27B-8bit"

mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 32768
```

## 19. 更新工具

```bash
cd qwen38-local
source .venv/bin/activate

uv pip install -U huggingface_hub mlx-dspark
mlx-dspark doctor
```

## 20. 局域网访问

把下面的 API Key 替换成自己的随机字符串：

```bash
mlx-dspark serve \
  --model "$MODEL_DIR" \
  --mode auto \
  --context-window 8192 \
  --host 0.0.0.0 \
  --api-key "替换成一段足够长的随机字符串"
```

客户端请求头：

```text
Authorization: Bearer 你的APIKey
```

不要把 `8080` 端口直接暴露到公网。

## 21. 常用排查命令

```bash
mlx-dspark doctor
```

```bash
curl http://127.0.0.1:8080/health
```

```bash
ps aux | grep '[m]lx-dspark'
```

```bash
du -sh models/*
```

```bash
df -h .
```

## 22. 停止服务

在运行服务的终端按：

```text
Control + C
```

## 官方参考

- uv：https://docs.astral.sh/uv/getting-started/installation/
- Hugging Face CLI：https://huggingface.co/docs/huggingface_hub/en/guides/cli
- MLX DFlash 2 推理工具：https://github.com/ARahim3/mlx-dspark
- 4-bit 模型：https://huggingface.co/mlx-community/Qwen3.8-27B-4bit
- 8-bit 模型：https://huggingface.co/mlx-community/Qwen3.8-27B-8bit
