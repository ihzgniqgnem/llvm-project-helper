# llvm-project-helper

在 GitHub Actions 上对 llvm-project 的指定提交/补丁做编译与测试的辅助仓库。

## 工作流：Build & test clang-format（手动触发）

输入参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `llvm_repo` | `ihzgniqgnem/llvm-project` | 拉取源码的 llvm-project 仓库 |
| `llvm_ref` | `7394ab089ce8f804ff4d769aec55fd3c81e5e139` | 构建基线（commit / 分支 / tag）|
| `patch_path` | `patches/0001-clang-format-Parse-lambdas-as-primary-expressions.patch` | 相对本仓库的补丁路径，用 `git am` 应用；留空则不应用 |

流程：

1. checkout 指定提交（`llvm_ref`）；
2. `git am` 应用补丁（保留补丁作者信息）；
3. CMake 配置：`Release` + `LLVM_ENABLE_ASSERTIONS=ON`，`LLVM_ENABLE_PROJECTS=clang`，不构建任何后端目标（`LLVM_TARGETS_TO_BUILD=` 为空）；
4. 构建 `FormatTests`（clang-format 单元测试，独立链接目标，依赖极少）与 `clang-format` 可执行文件；
5. 直接运行 `FormatTests` gtest 二进制，输出全部单元测试结果；
6. 运行 `check-clang-format` lit 目标（clang/test/Format 端到端测试）；
7. 上传 `unittest.log` / `build-unit.log` 构件。

## patches/

- `0001-clang-format-Parse-lambdas-as-primary-expressions.patch`：**[clang-format] Parse lambdas as primary expressions**，基于上游提交 `7394ab089ce8f804ff4d769aec55fd3c81e5e139`（四个改动文件的 blob 哈希与该提交完全一致，可干净应用）。
