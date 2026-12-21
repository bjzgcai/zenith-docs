---
title: CLI 与 Agent Skills 工作流
description: 安装 Zenith CLI，选择个人或机器权限，查询可用资源，预检训练任务并恢复未决操作。
---

# CLI 与 Agent Skills 工作流

本页示例适用于 Zenith CLI **0.3.9**。如果你只想确认训练能否提交，请先[查询资源](#查询资源和挂载)，再[检查训练准入](#检查训练准入)。从旧版本升级时请特别留意，`job submit --dry-run` 会把任务参数发送给平台，离线检查请用 `--dry-run=client`。

## 开始前准备

1. 在控制台打开 **账号设置 → API Token → CLI 与 skill**。选择 macOS 或 Linux 和对应的芯片架构，点击 **下载 .zip**。下载前无需新建 Token。
2. 解压后在该目录运行页面提供的 `sh install.sh`。安装程序会校验签名并安装配套的 CLI 和 Skill，随后引导登录。无需安装 Node.js、npm 或 Go。
3. 在新终端运行 `zenith --version`。若找不到命令，请检查 `~/.local/bin` 是否已加入 `PATH`。已预装 CLI 的开发机可直接检查版本和身份。

默认 Skill 目录为 `~/.agents/skills/zenith`。在支持该目录的 Agent 中开启新会话，通过 `$zenith` 调用。Skill 沿用当前 CLI 的身份和权限。不要把 Token、私钥或操作恢复密钥粘贴到对话中。

运行 `zenith update --check` 检查更新，确认后用 `zenith update --yes` 同步升级 CLI 和 Skill。升级前保留本地修改和未决操作记录。旧 npm 版的登录配置和回执不会自动迁移，切换前请先用旧客户端核对未决操作。

## 登录并核对权限

如果安装时已完成登录，直接检查 `auth status`。手动指定站点时，请将示例地址替换为你使用的平台地址。

```bash
export ZENITH_SITE=https://zenith.example.com/pt/api2
zenith auth login
zenith auth status --output json
zenith list-tools --effective
```

- **个人电脑**。首次登录时，在浏览器核对站点、账号和设备验证码。只查看资源可选 **仅查询**，需要创建和管理自己的开发机可选 **日常开发**。按需展开 **自定义授权范围**。有效的登录会被复用，修改已有权限请到 **账号设置 → API Token → 调整权限**。
- **开发机**。已初始化的机器可以用机器身份登录。权限不足时不会自动改用个人身份。需要显式选择个人登录可用 `zenith auth login --personal`。机主可分别调整 [CPU、常驻 GPU 和临时 GPU 的权限](/account/api-tokens#机器-cli-权限)。
- **脚本**。可安全注入 `ZENITH_API_TOKEN`，或用 `zenith auth login --token-stdin --no-input` 从标准输入读取。环境变量优先，手动输入前先清除该变量。不要把 Token 写入命令参数。
- **退出**。`zenith auth logout` 会撤销所选站点已保存的登录 Token 并移除本地记录。环境变量中的 Token 需另外清除和管理。若多处共用同一 Token，请先核对影响。

`auth status` 和 `list-tools --effective` 会联网，分别显示当前身份和按当前凭据筛选的命令。以下命令可离线查看所装版本支持的参数和权限。

```bash
zenith list-tools --filter operations:read --output json
zenith job submit --schema --output json
zenith worker launch --schema --output json
```

`scopes` 是常规执行所需的权限，`conditional_scopes` 列出指定选项等情形下的附加权限。预览有 `dry_run_scopes` 时用它替代常规范围，`credential` 说明凭据类型限制。某个接口的 `operation.scopes` 只涵盖该次请求。例如启动临时 GPU 还需要删除和读取回执的权限，以便处理分配失败的机器。

## 查询资源和挂载

先运行 `zenith projects list` 和 `zenith devbox list` 取得实际 ID。下面以项目在资源区 5 申请单节点 8 卡为例。请将 `PROJECT_ID`、`OFFERING_ID` 和 `INSTANCE_ID` 设为查询返回的项目、规格和开发机平台 ID。

```bash
zenith resources zones list
zenith resources offerings list --project-id "$PROJECT_ID" --class gpu
zenith resources offerings get "$OFFERING_ID" --project-id "$PROJECT_ID"
zenith resources queues list --project-id "$PROJECT_ID"
zenith resources my-group-resources list --project-id "$PROJECT_ID" --resource-zone 5 --nodes 1 --gpu 8
zenith images offering "$OFFERING_ID" --workload JOB --resource-zone 5
```

`resources` 下的命令只查询。`resources offerings` 和 `resources queues` 仍可查看个人可用规格和保障队列。项目授权不预留 GPU。训练候选返回的空闲卡数来自最近采样，队列有 8 张空闲卡也可能分散在多台机器上。

```bash
zenith storage list --output json
zenith resources get-volume-list
zenith resources buckets list
zenith storage mounts "$INSTANCE_ID"
```

`storage list` 汇总逻辑磁盘、存储桶挂载授权和对象访问来源。对象访问、原生挂载和临时凭据分别授权。`storage mounts` 与 `devbox mounts` 查看这台机器已观测到的挂载，需要 `instances:read` 和 `storage:read`。它们不会修改挂载。调整已有机器的挂载请使用[开发机管理](/compute/instances#调整已有开发机的项目与公共存储)。

## 检查训练准入

| 目的 | 命令 | 会检查什么 |
| --- | --- | --- |
| 离线检查参数 | `zenith job submit --dry-run=client` | 无需登录或联网，只检查本地输入。`admission_checked=false` 表示尚未核对权限、镜像、挂载、配额和路由。 |
| 初选规格 | `zenith resources admission` | 使用 `catalog:read` 查询指定规格的准入参考，保留 `allowed`、`blocked` 或 `unknown` 及原因。 |
| 提交前检查完整请求 | `zenith job submit --dry-run` 或 `--dry-run=server` | 将解析后的命令和参数传给平台检查。不会创建任务、扣费、预留资源或生成操作回执。服务不可用或检查失败时命令停止。 |

先做本地检查。不要在训练命令或参数中写入密钥。

```bash
zenith job submit --nodes 1 --gpu 8 --dry-run=client -- python train.py
zenith resources admission "$OFFERING_ID" --workload job --project-id "$PROJECT_ID" --resource-zone 5
```

从个人电脑运行且未指定源机时，用 `--image` 提供已登记的完整镜像地址。`train.py` 应已存在于镜像或显式挂载的目录中，CLI 不会上传本地文件。在已初始化的开发机上，可沿用源机镜像和共享挂载。核对工作目录、项目、挂载计划和扣费来源。

```bash
zenith job submit --project "$PROJECT_ID" --resource-zone 5 --nodes 1 \
  --offering "$OFFERING_ID" --image "$IMAGE_URL" --dry-run -- python train.py
```

常规命令行模式的在线预检需要 `catalog:read` 和 `jobs:create`。解析额外挂载需要 `storage:read`，继承源机挂载还需 `instances:read`。可重复使用 `--mount-disk`、`--mount-bucket` 指定已授权的名称或 ID。名称重复时改用 ID。预检不会实际运行脚本或验证文件内容。

**需要固定训练路由时**，在个人授权中另选 `jobs:place`，重新查询 `resources my-group-resources list`，从匹配的候选中取 `placement_id`，在预检和正式提交时都加上 `--placement "$PLACEMENT_ID"`。机器凭据和临时管理授权不能代替该权限。默认自动选择路由。指定的路由失效或不匹配时，请重新查询并核对目标。

## 提交和跟踪训练

确认预检结果、数据位置和费用后，才移除 `--dry-run` 正式提交。平台会重新检查准入。为本次提交设置唯一的 `INTENT`，保留原参数和回执。提交需要 `operations:read`，查询任务和日志需要 `jobs:read`。

```bash
zenith job submit --project "$PROJECT_ID" --resource-zone 5 --nodes 1 \
  --offering "$OFFERING_ID" --image "$IMAGE_URL" --intent "$INTENT" -- python train.py
```

用提交返回的 Zenith 任务 ID 或从 `zenith job list` 取得的 ID 查询状态。任务仍在等待时查看[等待原因](/workloads/training#如何读懂等待原因)，不要重复创建。

```bash
zenith job status "$JOB_ID" --details
zenith job nodes "$JOB_ID"
zenith job metrics "$JOB_ID" --minutes 60
zenith job logs "$JOB_ID" --log-num 100
```

需要停止时，核对目标后使用 `zenith job cancel "$JOB_ID" --intent "$CANCEL_INTENT" --wait`，为取消操作使用独立的意图名称。等待回执后再检查任务是否停止。取消不会删除历史、日志和存储。

若已授权 `experiments:read`，还可用 `zenith tracking projects list` 查看可见的实验项目，按实验项目 ID 查询 `zenith tracking runs list "$TRACKING_PROJECT_ID"`。读取实验不会额外授予底层任务、文件和开发机权限。

## 开发机启停、重启与改配

`devbox` 使用开发机列表返回的 25 位平台 ID。请同时核对机主、资源区和状态，勿用显示名称或厂商实例 ID 代替。下面的预览不会创建、启动或改配机器。

```bash
zenith devbox list --class gpu --output json
zenith devbox get "$INSTANCE_ID" --details
zenith devbox create --offering "$OFFERING_ID" --name gpu-dev-01 --resource-zone 5 --dry-run
zenith devbox start "$INSTANCE_ID" --dry-run
zenith devbox resize "$INSTANCE_ID" --offering-id "$OFFERING_ID" --dry-run
```

实际执行时选择所需的一项操作，移除 `--dry-run`，指定 `--intent` 并使用 `--yes` 确认。启停、重启和改配均需相应操作权限、`instances:read` 和 `operations:read`，改配还需 `catalog:read`。停止和重启会中断进程，改配也可能中断服务。开机进入 `WAITING_CAPACITY` 时可在[我的开发机申请](/compute/instances#新建或开机时等待-gpu)跟踪或取消。

常驻开发机的公钥请在[账号设置](/account/ssh-keys)中管理，连接方式见[开发机连接](/compute/connection)。临时 GPU 可用 `zenith worker launch --gpu 1 --dry-run` 预览。关闭终端只断开连接，保留期间仍会计费。用 `zenith worker list` 核对临时机器，不再需要时请先备份，再按 `zenith worker kill --help` 释放。

## 临时管理授权

1. 在浏览器登录页面选择 **查看可选管理权限**。根据账号资格，选择一个项目、一个资源区、某项目某资源区的一名成员，或一个项目与规格的组合。逐项勾选所需操作，核对目标 ID 后确认。
2. 回到终端运行 `zenith auth status` 核对授权及有效期，再用 `zenith list-tools --effective` 查看可用命令。该授权最长 **1 小时**，仅限批准的目标和操作。手动输入的 Token 和机器凭据不能获得管理授权，管理授权也不会增加提交训练的权限。
3. 在 **账号设置 → API Token → CLI 临时管理授权** 可缩小或撤销授权。需要更换目标或增加操作时，先核对未决回执，再退出并重新登录授权。

下列示例分别需要相应的项目管理权限。项目负责人和管理员可按授权查询普通成员、成员上限或受管任务。管理任务沿用 `job` 命令，查看管理范围列表时显式传入 `--scope managed`。

```bash
zenith projects members list --project-id "$PROJECT_ID"
zenith projects quotas list --project-id "$PROJECT_ID"
zenith job list --scope managed --project-id "$PROJECT_ID"
```

修改成员或额度、取消受管任务、调整项目规格授权等操作需要填写原因、指定唯一意图、交互确认并保留个人 `operations:read` 权限。调整项目规格前先检查直接授权和版本，`projects offerings grant` 与 `revoke` 需要 `--if-revision`。管理操作中断后只有原管理授权仍有效时才能恢复对应回执。

## 查看我的项目并申请存储凭据

```sh
zenith projects list --output json
zenith projects get "$PROJECT_ID" --output json
zenith storage sources --project-id "$PROJECT_ID" --output json
zenith storage objects --source-id "$SOURCE_ID" --prefix checkpoints --output json
zenith storage sts --source-id "$SOURCE_ID" --duration-seconds 900 --credentials-file ./sts.json --yes --output json
```

使用项目返回的稳定 ID，及该项目来源返回的 `id`；不要用名称或物理桶名替代。
Token 需 `projects:read` 读取我的项目，`storage sts` 签发临时凭据还需三项存储范围和所选桶或目录的读写授权。对象 SDK 的 key 必须包含返回的 `path_prefix`，不能越过该目录。
凭据仅写入新建 0600 文件，不进入终端输出。不要将文件内容粘贴到 AI 对话。
默认有效期 900 秒，最长 43200 秒，Token 需额外预留 60 秒有效期；撤销 Token 不会
立即撤销已签发云凭据。签发不会自动重试。

API 4.5.0 增加天翼 ZOS 临时凭据接入，需管理员完成对应账号、角色和地域的实际权限验证后启用；未启用时返回 503，请勿自动重试或改用长期密钥。使用返回的真实 endpoint 和 region，旧桶保留原地域，新存储优先华北 2。项目桶登记不代表已挂载到开发机。

## 数据集与项目存储路径

```bash
zenith datasets list
zenith datasets files "$DATASET_ID" --instance "$INSTANCE_ID"
zenith projects storage-paths "$PROJECT_ID"
```

`datasets files` 和 `datasets read` 在已挂载只读数据集的 Linux 开发机内执行，`--instance` 填本机 ID。请先检查挂载，缺少时在创建任务时用 `--mount-disk` 选择同区数据集。维护数据集还需要 `datasets:write` 和相应的维护资格。保存项目路径偏好需要 `storage:configure`，不会改变已有机器上的挂载。

## 回执恢复

操作超时、响应丢失或状态为 `UNKNOWN` 时，保留原始参数和意图。按手中的标识选择查询方式。

```bash
zenith operations recover --intent "$INTENT" --wait --output json
zenith operations get "$OPERATION_ID" --output json
zenith operations wait "$OPERATION_ID" --timeout-ms 120000 --output json
```

`operations recover` 只找回原回执，不会再次提交。请使用原站点和账号。回执成功后，仍需到 `devbox get` 或 `job status` 核对实际状态。超时和 Ctrl-C 只结束本地等待，不能换一个新意图重复提交。

确认操作已处于 `SUCCEEDED` 或 `FAILED` 且无需恢复后，才可以用 `operations forget --intent NAME` 清理本地记录。清理不会删除远端资源，但再次使用同名意图会生成新键，可能再次执行。

## 命令、范围与效果速查

API **4.25.0** 提供 **87** 项需要认证的操作。下表按用途列出[个人 API](/reference/personal-api)的操作名、相关 CLI 命令和**单次接口请求**所需权限。标为“仅 API”的操作没有独立的 CLI 命令。一个命令可能需要多项权限，请用 `--schema` 核对完整流程。临时管理授权和匿名读取 `/pt/api2/openapi.json` 不计入表内。

### 账号、项目与规格

| 操作名 | 相关命令 | 接口权限 | 用途 |
| --- | --- | --- | --- |
| `getCapabilities` | `zenith capabilities` | 有效身份即可 | 核对当前身份、范围、资源区和契约 |
| `getMyProfile` | `zenith whoami` | `profile:read` | 读取个人资料 |
| `getMyQuotaUsage` | `zenith quota` | `profile:read` | 读取配额用量 |
| `getMyCardHours` | `zenith card-hours show` | `profile:read` | 按扣费来源查看卡时 |
| `listMyProjects` | `zenith projects list` | `projects:read` | 列出已加入的项目 |
| `getMyProject` | `zenith projects get` | `projects:read` | 查看项目详情 |
| `listComputeOfferings` | `zenith resources` | `catalog:read` | 查看已分配规格，也可用 `zenith resources offerings list` |
| `listGuaranteedQueues` | `zenith resources queues` | `catalog:read` | 查看保障队列，也可用 `zenith resources queues list` |
| `listOfferingImages` | `zenith images offering` | `catalog:read` | 查看规格可用镜像 |
| `listImageCatalog` | `zenith images list` | `catalog:read` | 查询镜像目录 |
| `previewOfferingAdmission` | `zenith resources admission` | `catalog:read` | 检查规格准入参考 |

### 开发机与临时 GPU

| 操作名 | 相关命令 | 接口权限 | 用途 |
| --- | --- | --- | --- |
| `listDevMachines` | `zenith devbox list` | `instances:read` | 查看本人或项目可见的开发机 |
| `getDevMachine` | 仅 API | `instances:read` | 按厂商和实例 ID 查询 |
| `getDevMachineById` | `zenith devbox get` | `instances:read` | 按平台 ID 查询 |
| `createDevMachine` | `zenith devbox create` | `instances:create` | 创建开发机 |
| `startDevMachine` | 仅 API | `instances:start` | 按厂商和实例 ID 开机 |
| `startDevMachineById` | `zenith devbox start` | `instances:start` | 按平台 ID 开机 |
| `stopDevMachine` | 仅 API | `instances:stop` | 按厂商和实例 ID 停机 |
| `stopDevMachineById` | `zenith devbox stop` | `instances:stop` | 按平台 ID 停机 |
| `restartDevMachine` | 仅 API | `instances:restart` | 按厂商和实例 ID 重启 |
| `restartDevMachineById` | `zenith devbox restart` | `instances:restart` | 按平台 ID 重启 |
| `resizeDevMachine` | 仅 API | `instances:resize` | 按厂商和实例 ID 改配 |
| `resizeDevMachineById` | `zenith devbox resize` | `instances:resize` | 按平台 ID 改配 |
| `deleteDevMachine` | 仅 API | `instances:delete` | 按厂商和实例 ID 删除开发机 |
| `deleteDevMachineById` | `zenith devbox delete` | `instances:delete` | 按平台 ID 删除开发机 |
| `initializeCurrentCpuIdentity` | `zenith auth init-cpu` | `instances:initialize-cli` | 初始化机器身份，跟踪注入还需 `ssh-keys:read` |
| `getWorkerSession` | `zenith worker login` | `instances:read` | 读取临时 GPU 会话 |
| `updateWorkerSession` | `zenith worker launch` | `ssh:read` | 更新临时 GPU 会话 |

### 训练准入、任务与诊断

| 操作名 | 相关命令 | 接口权限 | 用途 |
| --- | --- | --- | --- |
| `listTrainingPlacements` | `zenith resources my-group-resources list` | `catalog:read` | 查看训练候选，取得路由 ID 另需 `jobs:place` |
| `precheckTrainingJob` | `zenith job submit` | `jobs:create` | 使用 `--dry-run=server` 检查训练请求，固定路由另需 `jobs:place` |
| `createTrainingJob` | `zenith job submit` | `jobs:create` | 提交训练，固定路由另需 `jobs:place` |
| `listTrainingJobs` | `zenith job list` | `jobs:read` | 查看训练任务列表 |
| `getTrainingJob` | `zenith job status` | `jobs:read` | 查看任务状态 |
| `getTrainingJobById` | `zenith job status` | `jobs:read` | 按平台 ID 查看任务状态 |
| `getTrainingJobLogs` | `zenith job logs` | `jobs:read` | 查看训练日志 |
| `getTrainingJobLogsById` | `zenith job logs` | `jobs:read` | 按平台 ID 查看训练日志 |
| `getTrainingJobReplicas` | `zenith job status` | `jobs:read` | 查看训练副本 |
| `getTrainingJobReplicasById` | `zenith job nodes` | `jobs:read` | 按平台 ID 查看训练节点 |
| `cancelTrainingJob` | 仅 API | `jobs:cancel` | 按厂商和任务 ID 取消 |
| `cancelTrainingJobById` | `zenith job cancel` | `jobs:cancel` | 按平台 ID 取消 |
| `cancelTrainingJobCreation` | 仅 API | `jobs:cancel` | 请求取消尚未确认的创建操作 |
| `getTrainingMetrics` | `zenith job status` | `jobs:read` | 查看训练利用率 |
| `getTrainingMetricsById` | `zenith job metrics` | `jobs:read` | 按平台 ID 查看训练利用率 |

### 存储与数据集

| 操作名 | 相关命令 | 接口权限 | 用途 |
| --- | --- | --- | --- |
| `listMyMountDisks` | `zenith storage list` | `storage:read` | 查看已分配的挂载盘 |
| `getMyInstanceMountsById` | `zenith devbox mounts` | `instances:read` + `storage:read` | 按平台 ID 核对挂载，也可用 `zenith storage mounts` |
| `getMyInstanceMounts` | 仅 API | `instances:read` + `storage:read` | 按厂商和实例 ID 核对挂载 |
| `listMyBucketMounts` | `zenith storage bucket-mounts` | `storage:read` | 查看存储桶挂载授权 |
| `listMyObjectSources` | `zenith storage sources` | `storage:read` | 查看对象访问来源 |
| `listMyObjects` | `zenith storage objects` | `storage:read` | 列出授权范围内的对象 |
| `presignMyObjectUpload` | `zenith storage upload-presign` | `storage:write` | 申请单个对象上传链接 |
| `issueMyBucketSts` | `zenith storage sts` | `storage:read` + `storage:write` + `storage:sts` | 签发桶或目录临时凭据 |
| `listDatasets` | `zenith datasets list` | `datasets:read` | 列出可见数据集 |
| `getDataset` | `zenith datasets get` | `datasets:read` | 读取数据集信息 |
| `listDatasetFiles` | `zenith datasets files` | `datasets:read` | 列出数据集文件 |
| `readDatasetFile` | `zenith datasets read` | `datasets:read` | 读取数据集文件 |
| `writeDatasetFile` | `zenith datasets write` | `datasets:write` | 写入数据集文件 |
| `createDatasetDirectory` | `zenith datasets mkdir` | `datasets:write` | 新建数据集目录 |
| `renameDatasetFile` | `zenith datasets rename` | `datasets:write` | 重命名数据集文件 |
| `deleteDatasetFile` | `zenith datasets delete` | `datasets:write` | 删除数据集文件 |
| `getMyProjectStoragePaths` | `zenith projects storage-paths` | `storage:read` | 读取项目挂载路径偏好 |
| `setMyProjectStoragePath` | `zenith projects set-storage-path` | `storage:configure` | 保存项目挂载路径偏好 |

### 机器权限与公钥

| 操作名 | 相关命令 | 接口权限 | 用途 |
| --- | --- | --- | --- |
| `getMyMachineCliDefaults` | 仅 API | `cli-permissions:read` | 读取 CPU 和 GPU 默认策略 |
| `setMyMachineCliDefault` | 仅 API | `cli-permissions:write` | 保存同类机器默认策略 |
| `listMyMachineCliPolicies` | 仅 API | `cli-permissions:read` | 查找已初始化身份的机器 |
| `getMyMachineCliPolicy` | 仅 API | `cli-permissions:read` | 查看单机策略 |
| `setMyMachineCliPolicy` | 仅 API | `cli-permissions:write` | 保存单机覆盖 |
| `getMySshAccess` | 仅 API | `ssh:read` | 按厂商和实例 ID 查询 SSH 地址 |
| `getMySshAccessById` | `zenith devbox get` | `ssh:read` | 用 `--details` 查询 SSH 地址 |
| `listMyPublicKeys` | 仅 API | `ssh-keys:read` | 列出已登记的公钥 |
| `registerMyPublicKey` | 仅 API | `ssh-keys:write` | 登记个人公钥 |
| `getMyPublicKey` | 仅 API | `ssh-keys:read` | 查看单个公钥 |
| `deleteMyPublicKeyRegistration` | 仅 API | `ssh-keys:write` | 删除平台公钥登记 |
| `requestMyPublicKeyInjection` | 仅 API | `ssh:inject` | 按厂商和实例 ID 请求注入 |
| `requestMyPublicKeyInjectionById` | 仅 API | `ssh:inject` | 按平台 ID 请求注入 |
| `getMyPublicKeyInjectionStatus` | 仅 API | `ssh-keys:read` | 按厂商和实例 ID 查询注入结果 |
| `getMyPublicKeyInjectionStatusById` | 仅 API | `ssh-keys:read` | 按平台 ID 查询注入结果 |

### 实验、外部服务与回执

| 操作名 | 相关命令 | 接口权限 | 用途 |
| --- | --- | --- | --- |
| `listTrackingProjects` | `zenith tracking projects list` | `experiments:read` | 查看实验项目 |
| `getTrackingProject` | `zenith tracking projects get` | `experiments:read` | 查看实验项目详情 |
| `listTrackingRuns` | `zenith tracking runs list` | `experiments:read` | 列出实验运行记录 |
| `getTrackingRun` | `zenith tracking runs get` | `experiments:read` | 查看单次实验 |
| `getTrackingRunHistory` | `zenith tracking runs history` | `experiments:read` | 读取实验历史指标 |
| `getTrackingRunMedia` | `zenith tracking runs media` | `experiments:read` | 读取实验媒体 |
| `listExternalServices` | `zenith service list` | `jobs:read` | 列出已登记的外部服务 |
| `getExternalService` | `zenith service describe` | `jobs:read` | 查看服务支持的操作 |
| `issueExternalServiceToken` | `zenith service call` | `jobs:read` | 为本人任务申请短期服务凭据 |
| `getMyOperation` | `zenith operations get` | `operations:read` | 按操作号查询回执 |
| `findMyOperationByKey` | `zenith operations recover` | `operations:read` | 用原幂等键恢复回执 |

旧版手动挂载接口 `attachStorageAndRestart`、`configureStoppedInstanceMounts` 和单对象下载签名接口 `presignMyObjectDownload` 已撤出个人 API。请在控制台调整挂载或下载文件。需要脚本下载且具备相应读写授权时，可使用存储桶临时凭据。
