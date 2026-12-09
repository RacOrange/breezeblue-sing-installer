# Breezeblue 翻唱运行时安装器 1.0.19

安装器 1.0.19 面向 **鲸鲸 4.3.0+**：只安装翻唱运行时（Seed-VC、模型、ffmpeg、参考音和 `a-card/` 实验包），并写入宿主 `cover.dataRoot`；**不再内置或写入旧版 Breezeblue 插件 flow**。插件请到鲸鲸插件市场安装/更新 **Breezeblue 翻唱 2.3.2**，插件设置里的 `dataDir` 必须与安装器写入的 `cover.dataRoot` 一致。

> 鲸鲸 4.1.x / 4.2.x 请继续使用 [安装器 1.0.18](https://github.com/RacOrange/breezeblue-sing-installer/releases/tag/v1.0.18)。1.0.19 会拒绝在低于 4.3.0 的鲸鲸上部署。

普通点歌用 Seed-VC 渲染整首，默认保留整首成品；微信语音按人声停顿切分，单条最多约 54 秒。2.3.2 插件通过宿主 `message.sendCover@1` 发送，不再依赖旧版本地语音发送器。

## A 卡实验版（DirectML）

本安装包附带 `a-card/` 实验包。AMD Radeon 用户安装完成后，在运行时根目录运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\a-card\setup.ps1 -RuntimeRoot "<你的运行时目录>"
```

它会安装 torch-directml 并应用 DirectML 兼容补丁；Seed-VC 换声走 A 卡，demucs 分离仍走 CPU。失败时运行 `a-card\collect.ps1` 回传诊断 zip。

优先测试型号：RX 6600 / 6650 XT / 6700 XT / 6750 XT / 6800 XT / 7600 / 7700 XT / 7800 XT；Windows 10 22H2 / Windows 11 23H2+；Adrenalin 24.9.1+。A 卡路径仍需实机反馈，不保证所有机型一次通过；详细说明见 `a-card/README.md`。

> 最新安装包：[下载最新安装包](https://github.com/RacOrange/breezeblue-sing-installer/releases/latest)

## 0. 最快安装

| 步骤 | 做什么 | 大约耗时 |
| --- | --- | --- |
| 1 | 下载 `Breezeblue-Sing-Installer-*.zip`，右键**全部解压**到普通文件夹 | 1 分钟 |
| 2 | 右键 `install.cmd` → **以管理员身份运行**，等它下载完 | 20–60 分钟 |
| 3 | 启动鲸鲸，到插件市场安装/启用 **Breezeblue 翻唱 2.3.2** | 3 分钟 |
| 4 | 插件设置把 `dataDir` 填成运行时 `data` 目录；再重启一次鲸鲸内核 | 2 分钟 |
| 5 | 把歌曲放入 `data/songs`，私聊发 `点歌 歌名` | 取决于歌曲长度和显卡 |

## 1. 安装前确认

- [ ] Windows 10/11 64 位
- [ ] NVIDIA 显卡（建议 6GB 显存以上）；A 卡实验版安装后运行 `a-card\setup.ps1`（DirectML，需实测反馈）
- [ ] 微信电脑版 **4.2**（当前只保证这个版本）
- [ ] 鲸鲸 **4.3.0 或更高**，并且能正常启动
- [ ] 磁盘可用空间 **10GB 以上**（C 盘不够会自动换到空间最大的盘）
- [ ] 安装时需要管理员权限
- [ ] 运行时的 `data` 目录与插件 `dataDir` 使用同一个绝对路径

> 不需要提前安装原版 breeze 翻唱插件。安装器不再安装旧版插件；2.3.2 由鲸鲸插件市场安装，旧版 `breeze-sing` / `breezeblue-sing` flow 会被备份后清理，避免重复抢点歌。

## 2. 下载与解压

1. 打开上面的 Releases 页面，下载最新的 `Breezeblue-Sing-Installer-*.zip`。
2. 右键 ZIP → **全部解压**，解压到普通文件夹，例如 `D:\Breezeblue`。
3. **不要**直接在压缩包里双击运行。

## 3. 安装

1. 进入解压后的文件夹，右键 `install.cmd` → **以管理员身份运行**。
   - 也可以双击 `Setup.cmd`，它会自动请求管理员权限。
   - 如果被安全软件拦截，选择允许；仍不行就右键 `install.cmd` 以管理员运行。
2. 黑窗口会开始下载，约 8–10GB。**不要关闭窗口**。
   - 断网/失败后重新运行 `install.cmd`，会继续下载。
   - 下载慢可以先开代理；安装器会使用系统代理。
3. 如果窗口提示输入鲸鲸目录，填你的鲸鲸安装文件夹，例如：
   ```
   D:\WhaleGirl
   ```
   （路径下应该有 `data\config.json`）
4. 运行到“运行时更新与 4.3.0 宿主配置”时，安装器会：
   - 备份鲸鲸配置；
   - 把 `data\config.json` 的 `cover.dataRoot` 写成运行时 data 目录；
   - 备份并清理旧版插件 flow 文件；
   - 更新 `cover.mjs`、`breeze-prep.mjs`、`render_cover.py` 等运行时脚本。
5. 安装完成后启动鲸鲸；首次安装如果需要 VB-CABLE，按提示重启一次。
6. 可以检查安装：
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\verify.ps1
   ```
   看到“全部检查通过”即可。

**装完的目录**：默认 `%USERPROFILE%\whale-cover`；如果 C 盘空间不足，会自动装到空间最大的盘，例如 `D:\whale-cover`。

## 3.5 鲸鲸装在带中文/空格的路径怎么办

如果鲸鲸装在类似 `D:\我的软件\whaleGirl` 的路径，安装器会自动扫描各盘根目录和浅层子目录（最多两层），通常能直接找到。

如果没找到：

1. 安装窗口会提示“鲸鲸安装目录”，直接粘贴完整路径，例如：
   ```
   D:\我的软件\whaleGirl
   ```
   然后回车。
2. 也可以带参数运行：
   ```bat
   install.cmd -WhaleGirl "D:\我的软件\whaleGirl"
   ```
3. 确认该路径下确实有 `data\config.json`。

路径可以包含中文和空格；手动在 PowerShell 里运行时，用双引号把路径包起来即可。

## 4. 安装 Breezeblue 翻唱 2.3.2

安装器只准备运行时；插件本体从鲸鲸插件市场安装：

1. 启动鲸鲸，确认内核和桥接都显示运行中。
2. 打开「插件市场」，搜索 **Breezeblue 翻唱**，安装 **2.3.2**（或更新版本）。
3. 启用插件，按提示确认所需权限。
4. 打开插件「设置」，至少确认：
   - `dataDir`：填运行时绝对路径下的 `data` 目录，例如 `D:\whale-cover\data`；
   - `coverCli`：一般留空会自动找到 `D:\whale-cover\tools\cover.mjs`；找不到时再手填；
   - `python`、`ffmpeg`：只有运行时不在默认盘时才需要手填。
5. 保存设置后，**重启一次鲸鲸内核**，让 2.3.2 生效。
6. 在插件设置或宿主配置里确认 `cover.dataRoot` 与 `dataDir` 是同一个目录：
   - 安装器已自动写入 `cover.dataRoot`；
   - 如果你手动移动过运行时，必须同时修改这两处，否则插件无法通过宿主发送成品。

如果以前装过旧版 `breeze-sing` / 旧 `breezeblue-sing` flow，安装器会备份到鲸鲸 `data\backup-sing-installer-*` 后清理；不要手动恢复旧的 `.flow.json`，否则可能和 2.3.2 重复响应点歌。

## 5. 插件设置

2.3.2 的设置以插件市场卡片里的 `settingsSchema` 为准。一般只需要改 `dataDir`；其余留默认即可。常用项：

```json
{
  "dataDir": "D:\\whale-cover\\data",
  "coverCli": "D:\\whale-cover\\tools\\cover.mjs",
  "python": "D:\\whale-cover\\engine\\venv\\Scripts\\python.exe",
  "ffmpeg": "D:\\whale-cover\\tools\\ffmpeg",
  "engine": "seedvc",
  "maxSeconds": 54,
  "onlyGroup": true,
  "autoRender": true
}
```

- `dataDir` 必须是绝对路径，并且与宿主 `cover.dataRoot` 完全一致；
- `maxSeconds` 默认 54，范围 10–180；
- `onlyGroup` 默认 `true`，即私聊只响应「唱」；想私聊也点歌就改成 `false`；
- 路径用正斜杠 `/` 或双反斜杠 `\\`；
- 其它主动唱歌相关设置见第 8 节。

## 6. 点歌与成品

1. 私聊机器人发送：
   ```
   点歌 加入的歌名
   ```
2. 插件会先生成或复用成品；已有成品库时优先复用，不重复渲染。
3. 整首渲染耗时随歌曲长度、模型和显卡变化；微信语音按人声停顿切分，单条最多约 54 秒。
4. 2.3.2 通过宿主发送语音/文件，不需要把微信窗口切到最前面；发送前仍会核验目标会话。
5. 如果点歌没反应，先确认插件已启用、`dataDir` 路径正确、鲸鲸内核重启过，并查看鲸鲸插件日志。

## 7. 可选：网易云会员曲目（cookie）

不配置也能用免费音源和本地歌曲；配置后可以下载会员曲目。

1. 用 Chrome / Edge 打开 `https://music.163.com` 并登录。
2. 安装 cookie 导出扩展，例如 **Get cookies.txt LOCALLY**。
3. 导出 `cookies.txt`（Netscape 格式），保存到运行时目录，例如：
   ```
   D:\whale-cover\cookies.txt
   ```
4. 在插件设置的 `neteaseCookies` 填这个文件的绝对路径，保存后重新点歌。

注意：

- 插件只保存 cookie 文件**路径**，不保存内容、不上传；
- 部分版权曲即使有会员也没有 API 下载地址，只能把音频放进 `data\songs` 当本地歌曲；
- cookie 会过期，失效后重新导出覆盖即可。

## 8. 首次参考音与主动唱歌

新安装默认进入方案 B，复用鲸鲸已经设置好的语音。鲸鲸和微信应处于运行状态。就绪后可执行：

```bat
install.cmd -OnlyStep reference -UseInstalledVoice
```

方案 B 失败时保留旧文件并提示原因，不回退到 Windows TTS。已经可用的参考音或自行导入的 WAV 会继续保留；想自行导入时，把参考音及对应清单放入 `ref/profiles`。

主动唱歌默认关闭。可在插件设置中开启并配置：

| 设置 | 作用 | 默认 |
| --- | --- | --- |
| `proactiveEnabled` | 是否主动唱歌 | false |
| `proactiveDryRun` | 只演练，不渲染/发送 | false |
| `proactiveIdleMinutes` | 微信空闲多少分钟后触发 | 120 |
| `proactiveDailyMax` | 每天最多几首 | 2（0 为暂停） |
| `proactiveQuietStart` / `proactiveQuietEnd` | 静默时段 | 22:30–09:00 |
| `proactiveCooldownMinutes` | 两次之间至少隔多久 | 360 |
| `proactivePrivateEnabled` / `proactiveRecipientIds` | 是否允许私聊及允许的主人 ID | 允许 / 空 |
| `proactiveGroupIds` | 允许的群 ID | 空 |
| `proactiveLibrary` / `synthLibraryDir` | 本地成品曲库开关与绝对路径 | false / 空 |
| `proactiveLiked` / `neteaseCookies` | 网易云收藏选曲与 cookie 路径 | false / 空 |

## 9. 常见问题

| 现象 | 处理 |
| --- | --- |
| 窗口一闪而过 | 用最新安装包；右键 `install.cmd` 管理员运行；还不行就看 `installer.log` 或截图错误 |
| 提示找不到鲸鲸 | 手动输入路径，如 `D:\WhaleGirl`（下面要有 `data\config.json`） |
| 提示需要鲸鲸 4.3.0+ | 本安装器只支持 4.3.0+；4.1.x/4.2.x 请用 1.0.18 |
| 下载慢/中断 | 开代理后重跑 `install.cmd`，会续传 |
| 插件市场找不到 2.3.2 | 确认鲸鲸版本为 4.3.0+、插件市场索引已刷新；旧版 flow 不能替代 2.3.2 |
| 点歌没反应 | 确认插件已启用、`dataDir` 与宿主 `cover.dataRoot` 一致、内核已重启；看插件日志 |
| 发送返回 `A_GPU_BACKEND_UNAVAILABLE` | 没有可用 CUDA/DirectML；N 卡更新驱动，A 卡运行 `a-card\setup.ps1`，不要用纯 CPU 冒充成功 |
| CUDA 报错 | 更新 NVIDIA 驱动；6GB 显存建议先渲染 30 秒左右 |
| 参考音不像 | 按第 8 节重新设置参考音 |

## 10. 升级 / 卸载

### 从旧版升级

1. 下载新版安装包并解压。
2. 右键 `install.cmd` → 以管理员身份运行。
3. 运行时脚本/宿主配置需要重新部署时执行：

   ```bat
   install.cmd -ForceSteps voice,seedvc,hostconfig
   ```

   等价 PowerShell：

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install.ps1 -ForceSteps voice,seedvc,hostconfig
   ```

| 步骤 | 更新的内容 |
| --- | --- |
| `seedvc` | Seed-VC 源码、渲染脚本、A-card 包 |
| `voice` | 旧版语音依赖（仅兼容保留） |
| `hostconfig` | 运行时脚本、宿主 `cover.dataRoot`、清理旧版插件 flow |
| `reference` | 重新生成参考音（会覆盖 `ref`，需要时再加） |

- **不要**删除 `.installer-state.json`，否则会重新走全部步骤；
- 模型和 venv 已存在，不会重新下载；
- 插件通过插件市场单独更新；升级后重启鲸鲸内核。

### 如果窗口显示“所有步骤均已完成，本次没有修改”

说明旧版本的安装状态还在，这不是新安装完成。按上面的 `-ForceSteps` 升级即可。

### 卸载

- 在插件市场停用/卸载插件即可停止功能；
- 删除运行时目录（默认 `%USERPROFILE%\whale-cover` 或安装时选的盘）；
- 安装器在鲸鲸 `data\backup-sing-installer-*` 里保留了配置和旧插件备份；
- VB-CABLE 可在“应用和功能”里卸载（2.3.2 宿主发送不依赖它，只有旧版本地发送器需要）。

## 11. 安全与隐私

- 安装器不包含任何人的 API Key、cookie、人设、聊天记录；
- 参考音只在你要生成时读取本机鲸鲸配置，不打包、不上传；
- 插件通过鲸鲸宿主核验目标会话后发送；不把私聊内容写入安装包；
- 第三方项目，请自行评估风险。

## 12. 安装包校验

下载后可以核对 SHA-256（Release 说明里有对应值）：

```powershell
Get-FileHash .\Breezeblue-Sing-Installer-*.zip -Algorithm SHA256
```

## 整首翻唱候选

普通点歌保留整首成品，根据分离后的人声低谷在每条最多约 54 秒的范围内分段。按顺序发送，上一条状态不确定则停止。闲时主动唱歌仍使用短段，优先选本地未唱的歌，并读取旧主动插件歌名记录用于去重。已有 30 秒成品不会自动延长，需重新从原曲点歌。

整首分段、历史去重、暂停及重放防重通过合成测试。实际 Seed-VC 整曲输出、方案 B 录音、微信逐条送达均要在目标机器专项验收。代发唱歌也已进入离线候选，真实群聊和私聊收件仍待授权验证。

## 跨会话代发唱歌

具体字段以 2.3.2 插件设置和市场教程为准。启用前请在插件设置中显式打开代发唱歌并填写允许的会话 ID；宿主已有代发白名单时，两个名单都必须通过，目标需要在当前账号的联系人缓存里能唯一定位。

绑定主人在私聊里可说「去「测试群」唱《歌名》」或「把《歌名》唱给爸爸听」。预览会显示目标与歌名，只有同一主人在同一私聊中输入提示的「唱歌确认 六位码」，并且未超过十分钟，才会下单和渲染。每次投递前重新核对联系人和白名单，目标无法核验时停发。

## RTX 50 系列 CUDA 兼容性

安装器读取 NVIDIA 显卡算力。Blackwell 选用 PyTorch 与 TorchAudio 2.7.1 的官方 cu128 Windows 轮子，其他已支持显卡可沿用通过算子验证的环境。安装时会实际执行 GPU 张量计算。旧安装如果报 PyTorch 与显卡不兼容，运行 `install.cmd -OnlyStep deps`，然后跑完整安装以同步运行时文件。第一次安装仍默认进入方案 B，已有可用参考音继续保留。
