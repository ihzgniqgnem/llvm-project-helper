# llvm-project-helper

在 GitHub Actions 上对 llvm-project 的指定提交/补丁做编译与测试的辅助仓库。

## 工作流：Build & test clang-format（手动触发）

输入参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `llvm_repo` | `ihzgniqgnem/llvm-project` | 拉取源码的 llvm-project 仓库 |
| `llvm_ref` | `7394ab089ce8f804ff4d769aec55fd3c81e5e139` | 构建基线（commit / 分支 / tag）|
| `patch_path` | `patches/0001-clang-format-Parse-lambdas-as-primary-expressions.patch` | 相对本仓库的补丁路径，用 `git am` 应用；填 `none` 则不应用（构建未打补丁的基线，用于 A/B 对照）。注意 GitHub 会把空字符串输入回落为默认值，基线对照必须显式填 `none` |

流程：

1. checkout 指定提交（`llvm_ref`）；
2. `git am` 应用补丁（保留补丁作者信息；`none` 跳过）；
3. CMake 配置：`Release` + `LLVM_ENABLE_ASSERTIONS=ON`，`LLVM_ENABLE_PROJECTS=clang`，不构建任何后端目标（`LLVM_TARGETS_TO_BUILD=` 为空）；
4. 构建 `FormatTests`（clang-format 单元测试，独立链接目标，依赖极少）与 `clang-format` 可执行文件；
5. 直接运行 `FormatTests` gtest 二进制，输出全部单元测试结果；
6. 构建 `check-clang-format` lit 目标（其依赖包含 `clang-format-check-format`——用刚构建的 clang-format 对 clang/lib/Format 等源码做格式自检；自检失败会被记录为警告与步骤摘要，不阻断后续步骤）；随后补建 `clang` 驱动等工具并直接以 lit 运行 `clang/test/Format`；
7. 上传 `unittest.log` / `build-unit.log` / `litbuild.log` / `lit.log` 构件。

## 已完成的实测记录（基线 7394ab089ce8）

| 运行 | 补丁 | 结果 |
| --- | --- | --- |
| [49235692208](https://github.com/ihzgniqgnem/llvm-project-helper/actions/runs/49235692208) | 应用 | FormatTests 1320/1320 通过；lit 步骤因旧版探测缺陷未执行 |
| [49240162243](https://github.com/ihzgniqgnem/llvm-project-helper/actions/runs/49240162243) | 应用 | FormatTests 1320/1320；格式自检 3 文件失败，lit 未到 |
| [49276365801](https://github.com/ihzgniqgnem/llvm-project-helper/actions/runs/49276365801) | 应用（意外，见下） | 同上，自检失败第二次复证 |
| [49276370902](https://github.com/ihzgniqgnem/llvm-project-helper/actions/runs/49276370902) | 应用 | FormatTests 1320/1320；lit 直跑因 clang 驱动未构建受阻（旧版工作流） |
| [49303580251](https://github.com/ihzgniqgnem/llvm-project-helper/actions/runs/49303580251) | 应用 | FormatTests 1320/1320；自检失败恰好 3 个目标；lit 34/34 全部通过 |
| [49303586723](https://github.com/ihzgniqgnem/llvm-project-helper/actions/runs/49303586723) | 未应用（none） | 全绿：格式自检 0 失败、lit 34/34 通过 |

说明：第三次运行本意为基线对照，但当时以空字符串触发 `patch_path`，被 GitHub 回落为默认补丁路径，实际仍打了补丁；该问题已通过 `none` 哨兵值修复。

## patches/

- `0001-clang-format-Parse-lambdas-as-primary-expressions.patch`：**[clang-format] Parse lambdas as primary expressions**，基于上游提交 `7394ab089ce8f804ff4d769aec55fd3c81e5e139`（四个改动文件的 blob 哈希与该提交完全一致，可干净应用）。

评审结论摘要：该补丁修复了条件表达式中尾置返回 lambda 的解析缺陷（有效），但会改变「赋值 + 换行尾置返回 lambda」的函数体缩进，导致 `clang-format-check-format` 自检在 3 个文件上失败（补丁未触碰的 `TokenAnnotator.cpp`、`UnwrappedLineParser.cpp` 及补丁自身新增代码），按上游标准需修改后合并。详见评审报告。
