# AGENTS.md

本仓库（Meta Cue for Windows）面向后续开发与发布的 Agent 统一规范如下。

## 构建输出路径

- **正式部署目录**：`D:\Portable\MetaCue`
  - 本机开机自启快捷方式（`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\MetaCue.lnk`）固定指向 `D:\Portable\MetaCue\MetaCue.exe`。
  - 发布新版本时，统一使用构建脚本输出到该目录：
    ```powershell
    ./build.ps1 -OutputDir "D:\Portable\MetaCue"
    ```
  - 仅做临时编译验证、不打算覆盖本机正在使用的版本时，可直接运行 `./build.ps1`（默认输出到仓库内的 `artifacts/win-x64`，已加入 `.gitignore`）。
- **部署注意事项**：
  - 覆盖 `D:\Portable\MetaCue` 前，如果 `MetaCue.exe` 正在运行，需先退出正在运行的实例（托盘右键“退出”或结束 `MetaCue.exe` 进程），避免文件占用或单实例锁导致新版无法启动。
  - 保持输出目录完整（包含 `MetaCue.exe`、`MetaCue.dll`、`.deps.json`、`.runtimeconfig.json` 等文件），不要只复制单个 `.exe`。

## 版本信息与 Git Tag 规范

`MetaCue/MetaCue.csproj` 已配置 `ResolveGitVersion` 目标，构建/发布时会自动通过 `git describe --tags --long --dirty --always` 将当前 Git 版本信息写入 `MetaCue.exe` 与 `MetaCue.dll` 的 Windows 文件属性：

- **文件版本（`FileVersion`）**：`Major.Minor.Patch.CommitsSinceTag`（例如位于 `v0.1.0` 时为 `0.1.0.0`；领先 3 个提交时为 `0.1.0.3`）。
- **产品版本（`ProductVersion` / `InformationalVersion`）**：
  - 恰好位于 tag 且工作区干净：`vX.Y.Z+g<sha>`（例如 `v0.1.0+g9daef18`）
  - 领先 tag N 个提交：`vX.Y.Z-<N>-g<sha>`
  - 工作区有未提交修改：末尾自动附带 `-dirty`

### 每次正式构建到 `D:\Portable\MetaCue` 的必备流程

1. **先提交改动**：确保工作区干净（`git status` 无未提交变更），不要把带有 `-dirty` 标记的构建作为正式版本部署到 `D:\Portable\MetaCue`。
2. **打语义化 Git Tag**：为本次发布对应的提交创建附注标签（`vX.Y.Z`），保证构建出的 EXE 能精确回溯到对应的 Git tag 与提交状态：
   ```powershell
   git tag -a v0.1.1 -m "Meta Cue v0.1.1"
   ```
   > 禁止移动或覆盖已经对应过已发布 EXE 的历史 tag；如有新改动，请递增版本号创建新 tag。
3. **执行构建与部署**：
   ```powershell
   ./build.ps1 -OutputDir "D:\Portable\MetaCue"
   ```
   `build.ps1` 会先运行 `MetaCue.Tests`，测试通过后再发布并输出版本信息。
4. **校验产物版本属性**：部署后必须核对 EXE 文件属性中的 `FileVersion` 与 `ProductVersion`，确认与目标 tag 及当前提交哈希一致且不含 `-dirty`：
   ```powershell
   (Get-Item "D:\Portable\MetaCue\MetaCue.exe").VersionInfo | Format-List FileVersion, ProductVersion, ProductName
   ```
5. **推送时同步推送 Tag**：向远端推送主分支时，一并推送新创建的版本 tag（例如 `git push origin main --follow-tags` 或 `git push origin vX.Y.Z`）。
