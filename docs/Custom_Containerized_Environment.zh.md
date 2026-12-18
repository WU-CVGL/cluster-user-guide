[English](Custom_Containerized_Environment.md) | [简体中文](Custom_Containerized_Environment.zh.md)

<a id="build-and-use-a-custom-container-image"></a>
# 构建和使用自定义容器镜像

本操作指南介绍常规的 CVGL Harbor 工作流。它假定所选机器已经安装 Docker，并且你有权在该机器上构建镜像。

[`examples/environments`](../examples/environments/README.zh.md) 下的文件是历史参考。使用前应审查并固定所有依赖；示例存在并不表示对应镜像目前仍能成功构建或运行。

<a id="1-choose-and-pin-a-base-image"></a>
## 1. 选择并固定基础镜像

优先使用由管理员认可、镜像到 `harbor.cvgl.lab` 的镜像。使用带版本的标签；需要可复现性时使用 digest：

```dockerfile
FROM harbor.cvgl.lab/<project>/<base-image>:<version-tag>
# Stronger reproducibility with a pinned digest:
# FROM harbor.cvgl.lab/<project>/<base-image>@sha256:<digest>
```

避免使用 `latest` 等浮动标签。兼容性取决于框架、驱动、编译器、CUDA 版本以及所有已编译扩展。

<a id="2-trust-the-harbor-ca"></a>
## 2. 信任 Harbor CA

登录节点已经在 `/etc/docker/certs.d/harbor.cvgl.lab/cvgl.crt` 安装 Harbor 证书；不要重复安装，也不要重启共享 Docker daemon。在个人设备上，下载 [`cvgl.crt`](https://cvgl.lab/cvgl.crt)，并按照[集群入门](Getting_started.zh.md#3-enroll-the-cluster-ca-when-required)操作。

对于个人 Linux 机器上的 Docker Engine，还要把证书放进 Docker 为该 registry 使用的证书目录：

```bash
sudo install -d -m 0755 /etc/docker/certs.d/harbor.cvgl.lab
sudo install -m 0644 cvgl.crt /etc/docker/certs.d/harbor.cvgl.lab/cvgl.crt
```

Docker Desktop 和 rootless Docker 使用不同的位置；请根据 [Docker registry 证书文档](https://docs.docker.com/engine/security/certificates/)完成对应安装。

<a id="3-log-in-without-exposing-the-password"></a>
## 3. 登录且不暴露密码

交互使用时，让 Docker 提示输入密码：

```bash
docker login harbor.cvgl.lab --username <username>
```

在受控的自动化环境中，通过标准输入而不是命令行参数传递 secret：

```bash
printf '%s' "$HARBOR_PASSWORD" |
  docker login harbor.cvgl.lab --username <username> --password-stdin
```

Docker 可能会把凭据保存在 `~/.docker/config.json`；条件允许时请配置 credential store。TLS 信任与 Harbor 授权是两个独立检查。

<a id="4-write-the-dockerfile"></a>
## 4. 编写 Dockerfile

保持较小的构建上下文，并使用 `.dockerignore`。下面是在已认可基础镜像上扩展的最小示例：

```dockerfile
FROM harbor.cvgl.lab/<project>/<base-image>:<version-tag>

ARG DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8 PIP_NO_CACHE_DIR=1

COPY requirements.txt /tmp/requirements.txt
RUN python -m pip install --requirement /tmp/requirements.txt && \
    rm -f /tmp/requirements.txt
```

固定软件包和源码 checkout。包含 shell 运算符的 requirement 必须加引号，例如 `python -m pip install "nerfstudio>=1.0"`。不要通过 build argument 传递 token 或密码：build argument 和镜像层都不是 secret store。

<a id="5-build-on-the-login-node-with-buildx"></a>
## 5. 在登录节点上使用 Buildx 构建

在登录节点上，使用默认 Buildx builder，并向 Buildx 客户端进程添加 Harbor CA 目录：

```bash
IMAGE=harbor.cvgl.lab/<project>/<image>:<version-tag>
SSL_CERT_DIR=/etc/docker/certs.d/harbor.cvgl.lab \
  docker buildx build --builder default --load -t "$IMAGE" .
```

`--load` 会把结果放入本地 Docker 镜像存储。该命令不需要 `sudo`、重启 Docker 或绕过 TLS。

CA/DNS 根因和高级 builder 设置请参阅 [Buildx 与 Harbor](Buildx_and_Harbor.zh.md)。

如果 Dockerfile `RUN` 步骤需要站点代理，请把当前获准使用的 URL 作为非 secret build argument 传入：

```bash
SSL_CERT_DIR=/etc/docker/certs.d/harbor.cvgl.lab \
  docker buildx build --builder default --load \
  --build-arg http_proxy=<proxy-url> \
  --build-arg https_proxy=<proxy-url> \
  -t "$IMAGE" .
```

Build argument 只配置 `RUN` 步骤；它不会配置 Docker Engine，也不会配置 Buildx 客户端的基础镜像/token 流量。请参阅[网络与远程访问](Network_and_Remote_Access.zh.md#proxies-and-mirrors)。

<a id="legacy-fallback"></a>
### Legacy fallback

如果 Buildx 命令失败，legacy builder 仍可作为兼容 fallback：

```bash
DOCKER_BUILDKIT=0 docker build -t "$IMAGE" .
```

应诊断 Buildx 的失败阶段，而不是改变 TLS 或认证语义。

<a id="6-tag-and-push"></a>
## 6. 添加标签并推送

如果本地构建使用了不同的标签，请添加完整的 Harbor 引用，然后显式推送：

```bash
docker tag <local-image>:<local-tag> \
  harbor.cvgl.lab/<project>/<image>:<version-tag>
docker push harbor.cvgl.lab/<project>/<image>:<version-tag>
```

镜像内容变化时使用新的、有意义的版本标签，确认项目权限，并记录得到的 digest。

<a id="7-use-the-image-with-determined"></a>
## 7. 在 Determined 中使用镜像

在任务配置中引用已推送的标签或固定的 digest：

```yaml
environment:
  image: harbor.cvgl.lab/<project>/<image>:<version-tag>
```

原生任务规划和提交请参阅 [Determined compute 指南](Determined_AI_User_Guide.zh.md)，agent 辅助操作请参阅规范的 [MCP 工作流](https://github.com/WU-CVGL/determined_cluster_mcp/blob/main/docs/agent-workflow.zh.md)。代码、数据集、checkpoint 和输出请遵循[共享存储](Shared_Storage.zh.md)。镜像应保存运行环境；不断变化的数据和运行产物应放在共享存储上。

<a id="keep-determineds-packages-out-of-your-python-environment"></a>
### 不让 Determined 的包进入你的 Python 环境

每个任务启动时都会用 `"$DET_PYTHON_EXECUTABLE" -m pip install --user` 安装集群的 Determined SDK，`DET_PYTHON_EXECUTABLE` 默认为 `python3`。pip 会把 SDK 及其依赖（例如 `requests<2.32`）装到 `/run/determined/pythonuserbase`。之后，任何读取 user site-packages 且 Python 版本相同的解释器都会导入这些版本，而不是你环境中的版本。标准虚拟环境不会读取它们。

要让固定版本的环境保持不变，请把它装在虚拟环境中，并给 Determined 一个单独的解释器：

```dockerfile
RUN python3 -m venv /opt/venv && \
    /opt/venv/bin/python -m pip install --requirement /tmp/requirements.txt
RUN python3 -m venv --system-site-packages /opt/det-python
ENV DET_PYTHON_EXECUTABLE=/opt/det-python/bin/python
```

用 `/opt/venv/bin/python` 运行你的代码，例如 `det cmd run '/opt/venv/bin/python train.py'`。导入 `determined` 的代码（例如 Core API 训练）需要在自己的解释器中安装 SDK，因此这种拆分只适用于不导入它的代码。

- `DET_PYTHON_EXECUTABLE` 不能是该虚拟环境本身；Dockerfile 也不能在未设置它时把 `/opt/venv/bin` 放在 `PATH` 最前面，否则任务会以 `Can not perform a '--user' install. User site-packages are not visible in this virtualenv.` 失败。
- 当镜像的系统 Python 以 `externally-managed-environment` 拒绝 pip 时（Debian 12 及以后、Ubuntu 23.04 及以后），这个单独的解释器同样可用。
- 每个任务启动时，pip 都会下载 SDK 缺少的依赖。可在镜像中预先安装一次以节省时间：`RUN /opt/det-python/bin/python -m pip install https://github.com/WU-CVGL/determined/releases/download/<version>/determined-<version>-py3-none-any.whl`。

<a id="pip-inside-tasks"></a>
### 任务中的 pip

未设置 `environment.image` 的任务运行在集群的默认镜像 `harbor.cvgl.lab/library/pytorch-ngc-dev:0736b6d-tb2.20.0` 中：即 Determined 的 `pytorch-ngc-dev:0736b6d` 加上 TensorBoard 2.20.0。

在每个任务中，pip 的默认索引都是辅助服务虚拟机上的集群 PyPI 缓存，使用其在集群 100G 局域网上的地址（`http://192.168.233.8:5000/index/`；s8030 主机不在该局域网上，其资源池使用校园网地址 `http://10.0.1.68:5000/index/`）。缓存使用北外镜像。若镜像缺少所需版本，可单独运行 `pip install --index-url https://pypi.org/simple/ <package>`。集群内网默认使用以下设置。

```text
PIP_INDEX_URL=http://192.168.233.8:5000/index/
PIP_TRUSTED_HOST=192.168.233.8
PIP_CONFIG_FILE=/dev/null
PIP_NO_CACHE_DIR=1
```

`PIP_CONFIG_FILE=/dev/null` 会关闭所有 pip 配置文件，因此镜像中的 `pip.conf` 在任务中不生效，`pip config set` 在任务中也会失败。`PIP_CONFIG_FILE=`（留空）会让这些配置文件重新生效，但 master 的 `PIP_INDEX_URL` 仍会覆盖其中的 `index-url`，镜像中的 `ENV PIP_INDEX_URL` 同样会被它替换：请在 `environment_variables` 中设置所需的索引。单条命令请使用 `--index-url`，或在任务配置中设置这些变量；任务自己的 `environment_variables` 会按名称覆盖 master 的设置：

```yaml
environment:
  image: harbor.cvgl.lab/<project>/<image>:<version-tag>
  environment_variables:
    - PIP_INDEX_URL=https://pypi.org/simple
    # - PIP_CONFIG_FILE=
```

uv 不读取 pip 的设置，集群也没有为它设置默认索引。要使用该缓存，请将 `UV_DEFAULT_INDEX` 设为该缓存的地址；此时基于 PyPI 生成的 `uv.lock` 会使 `uv sync --locked` 失败，而 `uv sync --frozen` 可以正常使用。

shell 的 `tensorboard` 服务不会安装任何包：自定义镜像需要自带 TensorBoard 2.9 或更新版本才能使用它。

<a id="troubleshooting"></a>
## 故障排查

- 默认 Buildx 构建在请求 `https://harbor.cvgl.lab/service/token` 时报告 `x509: certificate signed by unknown authority`：使用文档中的 `SSL_CERT_DIR` 运行该 Buildx 命令。
- `unauthorized` 或 `denied`：重新运行 `docker login` 并确认你有权访问对应 Harbor project。这是授权失败，不是 CA 失败。
- builder 报告 DNS lookup 失败或独立 BuildKit registry 错误：使用 [Buildx 与 Harbor](Buildx_and_Harbor.zh.md#failure-stages)中的三层诊断。
- package constraint 产生类似 `=0.16.0` 的文件：给传入 shell 的完整 requirement 加引号。
- Determined 任务看不到代码或输出：检查 bind mount，并使用已认可的共享存储根目录。
- 任务以 `externally-managed-environment` 或 `Can not perform a '--user' install` 失败：按[不让 Determined 的包进入你的 Python 环境](#keep-determineds-packages-out-of-your-python-environment)给 Determined 单独的解释器。
- 任务中的 `pip config set` 以 `ERROR: Fatal Internal error` 失败：按[任务中的 pip](#pip-inside-tasks)用 `--index-url` 或 `environment_variables` 设置索引。
