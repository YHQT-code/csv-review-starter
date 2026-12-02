# CSV 审查模板

[English](README.md)

在拉取请求中审查 CSV 的增删改，并在合并订单和发货表前核对预计行数。模板内置两项 DataKit 检查及合成样例，可以直接在 GitHub Actions 上运行。

[使用此模板](https://github.com/YHQT-code/csv-review-starter/generate) · [工作流](.github/workflows/review-csv.yml)

创建仓库前可以直接查看托管运行结果。[通过的样例](https://github.com/YHQT-code/csv-review-starter/actions/runs/46776682384) · [被拦截的样例 PR](https://github.com/YHQT-code/csv-review-starter/pull/1)

## 在 GitHub 上试用

1. 用模板创建仓库。在新仓库打开 **Actions → CSV review → Run workflow**，选择 `normal` 并运行。
2. 打开运行摘要。对账显示新增、删除、修改、未变各 1 行。合并预检显示内连接、左连接、右连接和全外连接的预计行数均为 3。
3. 再运行一次，选择 `demonstrate-failure`。备用发货表会让一条订单找不到匹配，检查因此失败。摘要仍会显示计数，四类连接分别预计生成 2、3、3、4 行。

新建、更新或重新打开拉取请求时，检查会使用正常数据运行。如果新仓库没有 **Actions** 选项卡，请核对仓库的 Actions 设置。[GitHub Actions 设置](https://docs.github.com/zh/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)

## 换成自己的 CSV

- **订单对账。** 在工作流中设置 `before`、`after` 和 `key`。样例按唯一键 `order_id` 比较 `data/orders-baseline.csv` 和 `data/orders.csv`。基准表是提交到仓库的快照。确认一批新数据可作为后续对账依据时，手动更新基准表。默认检查会统计有效的增删改，并允许这些变化。
- **合并预检。** 在工作流中设置左右两份文件的路径以及 `key-pairs`。样例将当前订单的 `order_id` 与 `data/shipments.csv` 中的 `order_ref` 配对。同一个键在左右表都重复、左表任何行的键为空或未匹配，或预计内连接超过 5,000 行时，检查会失败。失败演示使用 `examples/shipments-missing-match.csv`。

使用带表头、逗号分隔的 UTF-8 CSV。每份文件最多 2 MiB、20,000 行数据和 100 列。键按原始文本匹配，`001` 和 `1` 会被视为两个键。工作流使用只读权限，不需要配置密钥。摘要只显示计数；提交到公开仓库的 CSV 本身仍然公开。

已有仓库可以把工作流复制到 `.github/workflows/`，再替换文件路径和键列。若要保留失败演示，也请提供备用 CSV。首次在拉取请求中运行后，可将 **CSV review** 设为合并前必须通过的状态检查。[GitHub 状态检查说明](https://docs.github.com/zh/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)

[CSV 对账网页版](https://yhqt-code.github.io/hanziva-labs/datakit/compare/zh/) · [CSV 合并预检网页版](https://yhqt-code.github.io/hanziva-labs/datakit/join/zh/) · [MIT 许可证](LICENSE)
