<p align="center"><img src="assets/hexsight-mark.svg" width="72" alt="HexSight"></p>

<h3 align="center">HexSight check for GitHub Actions</h3>
<p align="center">Leaked keys, loose database rules and risky packages, caught on every push.</p>

<p align="center">
  <a href="https://hexsight.app"><b>HexSight</b></a> ·
  <a href="https://www.npmjs.com/package/hexsight">npm</a> ·
  <a href="action.yml">Read action.yml</a> ·
  <a href="https://github.com/Hex-Sight/changelog">Changelog</a> ·
  <a href="https://x.com/hexsightapp">X</a>
</p>

<p align="center">
  <img src="assets/badge-runs.png" height="28" alt="runs hexsight 0.4.0">
  <img src="assets/badge-uploads.png" height="28" alt="uploads: nothing">
  <img src="assets/badge-licence.png" height="28" alt="licence: free to use">
</p>

---

```yaml
# .github/workflows/hexsight.yml
name: HexSight check
on: [push, pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Hex-Sight/hexsight-action@v1
```

Each problem shows on its file and line in the pull request. The full report goes to the run's summary page. The step fails when a problem is `high` or worse.

#### Options

| Input | Default | What it does |
|---|---|---|
| `fail-on` | `high` | Lowest level that fails the step: `critical`, `high`, `medium`, `low` or `never` |
| `path` | `.` | Folder to check |
| `badge` | none | File to write an SVG grade badge to, like `.github/hexsight.svg` |
| `version` | `0.4.0` | Which `hexsight` npm version to run. Pinned on purpose, so a new release never runs until you choose it. |

| Output | What it holds |
|---|---|
| `grade` | A to F, or `?` when there was nothing to grade |
| `score` | 0 to 100 |
| `problems` | How many problems were found |

#### What it reads

The files git would commit. It never uploads your code, never calls an AI and needs no account. It runs the public [`hexsight`](https://www.npmjs.com/package/hexsight) package, so you can run the same check on your own computer:

```
npx hexsight
```

#### Feedback

Found a false alarm or a miss? [Open an issue](https://github.com/Hex-Sight/hexsight-action/issues/new/choose). To report a security problem privately, see [SECURITY.md](SECURITY.md).

<sub>Part of <a href="https://hexsight.app">HexSight</a>. Free to use. All rights reserved.</sub>
