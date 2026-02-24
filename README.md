# github-actions-geekbench6-arm64

在 GitHub Actions 的 Ubuntu 22.04 ARM64 runner 上运行 Geekbench 6，并输出分数。

## 文件说明

- `.github/workflows/geekbench6-arm64.yml`：工作流主文件

## 使用方式

1. 新建 GitHub 仓库并推送本目录内容。
2. 打开仓库的 **Actions** 页面。
3. 运行 **Geekbench 6 on GitHub Actions ARM64**（`workflow_dispatch`）。
4. 查看 Job Summary 里的 Single/Multi 分数。
5. 需要原始输出时，下载 artifact `geekbench6-result`。

## 备注

- 当前 runner 标签使用 `ubuntu-22.04-arm`。
- 若你的仓库不可用该标签，可改为 `ubuntu-24.04-arm` 再试。
- `GEEKBENCH_URL` 默认是 `Geekbench-6.4.0-LinuxARMPreview`，后续版本可在 workflow 里更新。
