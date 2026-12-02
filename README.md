# CSV Review Starter

[简体中文](README.zh-CN.md)

Review CSV changes in pull requests and check the projected order-to-shipment join before merging. The template runs two DataKit checks on GitHub Actions and includes synthetic data you can try immediately.

[Use this template](https://github.com/YHQT-code/csv-review-starter/generate) · [Workflow](.github/workflows/review-csv.yml)

See the hosted results before creating a repository. [Passing example](https://github.com/YHQT-code/csv-review-starter/actions/runs/46776682384) · [Pull request with a failed check](https://github.com/YHQT-code/csv-review-starter/pull/1)

## Try it on GitHub

1. Create a repository from the template. In your copy, open **Actions → CSV review → Run workflow**. Select `normal` and run it.
2. Open the run summary. The comparison shows one added, one removed, one modified, and one unchanged order. The audit projects three rows each for inner, left, right, and full outer joins.
3. Run it again and select `demonstrate-failure`. The alternate shipment file leaves one order unmatched. The check fails and the summary still shows the counts, including join projections of 2, 3, 3, and 4 rows respectively.

The same check runs when you open, update, or reopen a pull request using the normal inputs. If the Actions tab is unavailable in your copy, check the repository’s Actions settings. [GitHub Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository)

## Use your own CSV files

- **Compare orders.** Set `before`, `after`, and `key` in the workflow. The sample compares `data/orders-baseline.csv` with `data/orders.csv` on the unique `order_id` column. The baseline is a checked-in snapshot. Update it when you accept the new reference data. The default comparison reports changes while allowing valid additions, removals, and edits.
- **Check the join.** Set the left and right paths and `key-pairs`. The sample matches `order_id` from the current orders to `order_ref` in `data/shipments.csv`. The workflow fails if the same key repeats on both sides, any left row has a blank or unmatched key, or the projected inner join exceeds 5,000 rows. The demonstration input selects `examples/shipments-missing-match.csv`.

Use comma-delimited UTF-8 CSV with headers, up to 2 MiB, 20,000 data rows, and 100 columns per file. Keys are compared as exact text, so `001` and `1` stay distinct. The workflow uses a read-only token without secrets and reports counts without printing CSV records. Files committed to a public repository are public.

For an existing repository, copy the workflow into `.github/workflows/` and replace the sample paths and key columns with yours. If you keep the manual failure example, provide its alternate CSV too. To block merges, configure GitHub to require the **CSV review** status check after its first pull request run. [Required status checks](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-status-checks-before-merging)

[CSV Compare documentation](https://github.com/YHQT-code/hanziva-labs#check-csv-changes-in-github-actions) · [CSV Join Audit documentation](https://github.com/YHQT-code/hanziva-labs#check-csv-joins-in-github-actions) · [MIT license](LICENSE)
