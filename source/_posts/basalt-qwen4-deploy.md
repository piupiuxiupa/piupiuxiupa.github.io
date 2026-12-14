---
title: 用 Basalt 本地部署 Qwen4-35B-A3B：RTX 5070 12GB 显存实录
date: 2026-12-14 18:00:37
tags: [basalt, qwen4, local-llm, cuda]
categories: Posts
excerpt: RTX 5070 12GB + 32GB 内存的 Windows 宿主机，用 Basalt v0.7.3 + 社区 STQ 量化包本地跑 Qwen4-35B-A3B 的完整实录：CUDA 便携安装、release 包缺 project.toml 导致 uv sync 失效的坑、hf-mirror 下载校验、启动参数与实测性能。
---

一直想给手头的 agent 挂一个本地模型后端，不想事事都走云端 API。机器是家里那台 Windows 宿主机：RTX 5070，12GB 显存，32GB 内存。第一个看上的其实是同门的 Qwen3.8-Flash-Next（125B），但官方要求 37.6~54.8G 内存，32G 的机器直接排除。最后选了 Qwen4-35B-A3B：35B 总参量的 MoE，每个 token 只激活约 3B，架构是 DeltaNet 加稀疏注意力的混合体，原生上下文给到 1M。

但 12GB 显存装不下 35B 的全部权重，这是矛盾的起点。好在 MoE 的结构留了余地：真正吃显存的是路由专家，把这些"装不下的专家"放进系统内存、按需调度，12GB 的卡跑 35B 就成立。Basalt 就是干这个的推理引擎——专注 NVIDIA Blackwell（sm_120，RTX 50 系起步），专家自动驻留 RAM，对外说 OpenAI 兼容的 API，agent 侧直接接就行。

先说结果：昨晚部署完实测 decode 70.6 tok/s、prefill 120.5 tok/s，128K 上下文，文本和图片输入都正常，当日常 agent 后端够用。下面把整个过程记下来，坑比步骤多。

## 谁能跑：硬件门槛比想象中高

Basalt 对硬件的挑剔程度不低。GPU 必须是 Blackwell 架构（compute capability 12.0），也就是 RTX 50 系起步，30/40 系不用试了。驱动要 R580 及以上，我的 621.24 是满足的。另外它运行时加载 cuBLAS，CUDA 13 的 runtime DLL 得放在 PATH 上能找到的位置。内存这条最容易被低估——32GB 只是 12GB 显存档 pack 的下限，为什么，选档那节再讲。

## 选档：为什么是社区 STQ 包

Qwen4-35B-A3B 的 .basalt pack 有两个来源，我两个都看了看：

| 来源 | Pack | 在这台机器上的结论 |
|---|---|---|
| 官方 jesdga | NVFP4 / MXFP8 | 12GB 卡上驻留比例低，专家需要更多内存驻留，32G 不够 |
| 社区 florian862-art（STQ-Trellis） | 16GB / 12GB / 8GB 三档 | **选 2.750bpw-12GB 档** |

官方 NVFP4 被排除的原因很直接：12GB 的卡驻留比例低，装不下的专家全要压到内存里，需要 20G 以上的 RAM 给专家，32G 扣掉系统和 VM 就什么都不剩了。于是转向社区 florian862-art 的 STQ-Trellis 包，它对每个路由专家单独做 trellis 量化，码率在 1.50~4.00 bpw 之间浮动，一共三档。我拿的是 2.750bpw-12GB 档，账是这么算的：

- 专家占 10.46 GiB 显存，pack 文件本身 25.62 GiB；
- 装不下的专家留在宿主内存里；
- 固定开销约 4.5 GiB（带 DFlash 2 草稿模型），`--ple-io direct` 下宿主内存驻留大概在 11.5~13.6 GiB 之间。

这么一算就紧张了：32GB 总内存，系统自己吃掉约 5G，剩下的刚好够 Basalt 用。所以我的习惯是跑推理的时候把 VMware 里的 VM 内存砍到 4G，或者干脆暂停 VM——不这么做内存是真的会不够，这是昨晚实测出来的教训。

## CUDA 13：7-Zip 解包做便携安装

官方 CUDA 只提供 exe 安装器（local/network 两种），没有 zip 包。不想在宿主机上装一套完整 toolkit 的话，有个偷懒但有效的办法：直接用 7-Zip 把安装 exe 解开，拿到里面的 `CUDA\v13.0\bin`，把这个目录加进 PATH，就是等效的便携安装。Basalt 实际用到的就是 `cudart64_13.dll`、`cublas64_13.dll` 这几个 DLL。

改完 PATH 记得重开终端，用 `where.exe cublas64_13.dll` 确认真的生效了再往下走，不然后面 basalt 起不来还得回头排查。

## 解压 release 包

GitHub releases 里拿 `basalt-v0.7.3-windows-x64.zip`，80MB 左右。解压后可执行文件都在 `bin\` 目录下：`basalt.exe`（约 207MB）是主体，另外带 basalt-bench、basalt-probe、basalt-vision 几个工具。

## 装 Python 依赖：README 的 uv sync 是个坑

GitHub README 的 Quick start 是这么写的，在解压出来的目录里跑：

```sh
uv sync    # 用 uv.lock 锁定的包建 .venv
```

看起来顺理成章，我照做之后直接报错：找不到 project 文件。把 zip 翻了一遍才确认，**release 包里根本没有 project.toml，也没有 uv.lock**，只有一个 `requirements.txt`。也就是说 README 里那条 uv sync 对着 release 包是必然失败的；包内自带的 README 其实也只字未提 uv sync，只在源码构建的语境下给了 `pip install -r requirements.txt`。仓库文档和发布产物各说各话，这种坑也算开源项目的日常了。

正确的姿势是用 uv 直接按 requirements.txt 装：

```powershell
uv pip install -r requirements.txt
```

依赖很少，就 9 个锁了版本的包（numpy、jinja2、markupsafe、regex、pyyaml、tqdm、pillow、pypdf、psutil），装得很快。如果 uv 提示没有虚拟环境，先 `uv venv` 建一个再装，或者加 `--system` 装进系统 Python，都可以。

> 起服务之前可以顺手跑一遍 `bin\basalt.exe doctor`，它会把驱动、GPU、cuBLAS、Python 包这些缺什么一行一个报出来，还附修复建议，省得瞎猜。

## 下模型 pack：hf-mirror + aria2

25.6 GiB 的文件，直连 hf.co 在国内网络不通，裸下载必断，所以走了 hf-mirror 加 aria2 断点续传：

```powershell
aria2c -x 8 -s 8 -c "https://hf-mirror.com/florian862-art/Qwen4-35B-A3B-STQ-Basalt/resolve/main/Qwen4-35B-A3B-STQ-2.750bpw-12GB.basalt"
```

这一步有两个坑，都是下载过程中才暴露的：

> ⚠️ aria2 经过 hf-mirror 重定向之后，**落盘的文件名会变成一串哈希**而不是官方文件名。要先 `Rename-Item` 改回来，不然后面 serve 找不到 pack。
>
> ⚠️ 下载完成后用 `Get-FileHash -Algorithm SHA256` 对着仓库 README 里给的校验值核一遍。不匹配就说明传输坏了，删掉重下，`aria2c -c` 会接着断点续传，不用从头来。

这个体积别用浏览器直下，断了重来的成本太高。

## 启动：在 cmd 里跑，别用 PowerShell

先说一个很容易误判的点：PowerShell 5.1 不实时显示 exe 的 stderr，basalt 启动时长时间"无输出"多半是假象。我就吃过这个亏，对着 PowerShell 等了半天以为卡死了，换到 cmd 里跑才看到日志一直在正常滚动。

启动命令和参数是这么给的：

```cmd
bin\basalt.exe serve Qwen4-35B-A3B-STQ-2.750bpw-12GB.basalt --kv nvfp4 --max-context 131072 --ple-io direct --vision dynamic
```

参数为什么这么选：

| 参数 | 原因 |
|---|---|
| `--kv nvfp4` | KV cache 每 token 只占 7.0 KB（int8 是 11.8），12GB 的卡必须抠这点空间 |
| `--max-context 131072` | 128K 是 12GB 档的平衡档；架构上限虽然到 1M，往上拉容易 OOM |
| `--ple-io direct` | n-gram 表从 SSD 读、不占内存；换成 `--ple-io ram` 会另外锁 10.73 GiB，32G 机器扛不住 |
| `--vision dynamic` | 开图片输入；编码器借专家缓存的槽位，图片之间不驻留显存 |

首次加载权重要 1~5 分钟，这期间 `nvidia-smi` 能看到 GPU 进程在动，属于正常现象，别急着杀。控制台出现 `loaded` 就是就绪了。

## 验证与实测

先打 `/health` 接口，`loaded` 为真之后发第一条消息。model id 以 `/v1/models` 的返回为准，下面示例用 `qwen4` 代指：

```powershell
$body = '{"model":"qwen4","messages":[{"role":"user","content":"用一句话自我介绍"}],"max_tokens":64}'
(Invoke-RestMethod -Uri 'http://127.0.0.1:8080/v1/chat/completions' -Method Post -ContentType 'application/json' -Body $body).choices[0].message.content
```

昨晚的实测数据：decode **70.6 tok/s**、prefill **120.5 tok/s**，DFlash 2 投机解码在工作（`draft_n=56`），128K 上下文、文本加图片输入都正常。作为对比，这台机器上跑 Qwen3.8-Flash-Next（125B）只有 11.5 tok/s，速度差着一个数量级——所以 35B-A3B 才是这台机器的实用解，这个选择我现在觉得很值。

## 暴露给 agent

拓扑很简单：推理跑在 Windows 宿主机上，VMware 的 VM 没有 GPU 直通（Workstation 本来也不支持），所以 VM 里的 agent（我这边是 Hermes 和 DSH）走局域网 HTTP 调宿主的 8080 端口。agent 侧配一个 OpenAI 兼容的 provider，baseURL 指到 `http://<宿主IP>:8080/v1` 就通了。

> ⚠️ server 默认只监听 `127.0.0.1`，想对外访问要先改配置，防火墙只放行专用网络。这个后端目前是没有鉴权的，**千万别映射到公网**。

## 坑点速查

最后把踩过的坑汇总成一张表，下次再部署（或者帮别人部署）可以直接对照：

| 坑 | 解法 |
|---|---|
| README 说 `uv sync`，release 包却没有 project.toml / uv.lock | `uv pip install -r requirements.txt` |
| PowerShell 5.1 不显示 exe 的 stderr，看着像"无输出" | 换 cmd 跑，或把输出重定向到日志文件 |
| `$LASTEXITCODE` 是 9009 | exe 或命令路径不存在，递归搜 basalt.exe 定位 |
| 秒退 `-1073741515`（0xC0000135） | 缺 CUDA DLL，检查 PATH |
| aria2 + hf-mirror 下载后文件名变成哈希串 | `Rename-Item` 改回官方文件名 |
| 32GB 内存紧张 | 跑推理时把 VM 内存砍到 4G 或暂停 VM |

## 参考

- 项目仓库：https://github.com/jesdga95/basalt
- STQ 社区包：https://huggingface.co/florian862-art/Qwen4-35B-A3B-STQ-Basalt
- 官方 pack：https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt
- 官网：https://basaltllm.com
