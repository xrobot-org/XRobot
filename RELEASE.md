# 发版 / Releases

LibXR、XRobot（PyPI 上的 `xrobot`）和 LibXR_CppCodeGenerator（PyPI 上的 `libxr`）各自有版本号，
三个仓库总是一起发版，例如 LibXR V2.0.0、xrobot 1.0.0 与 CodeGenerator 6.0.0 一同发布。两个 Python 包都精确锁定同一个 xr-syntax
版本（`xr-syntax==X`），所以 xr-syntax 先发布。模块使用各自的 tag。

LibXR, XRobot (`xrobot` on PyPI) and LibXR_CppCodeGenerator (`libxr` on PyPI) are versioned
independently and always released together; for example LibXR V2.0.0, xrobot 1.0.0 and
CodeGenerator 6.0.0 are released together. Both
Python packages pin the same xr-syntax version exactly (`xr-syntax==X`), so xr-syntax is
released first. Modules keep their own tags.

## 验收 / Acceptance

发版前先在各仓库的 dev 上选定候选提交，再按下表的顺序逐项检查。每一项都使用这些候选提交。

Candidate commits are chosen on the dev line of each repository and checked in the order of the
table below. Every check uses these candidates.

| 检查项 Check | 内容 | Content |
| --- | --- | --- |
| `automatic` | LibXR 的自动测试 | LibXR's automatic tests |
| `backends` | 各平台后端的编译矩阵 | The compile matrix of the platform backends |
| `packages` | 两个 Python 包的测试，以及它们生成的代码 | The tests of both Python packages and the code they generate |
| `modules` | 官方模块的编译矩阵 | The compile matrix of the official Modules |
| `docs` | 文档网站的构建 | The build of the documentation website |
| `bsp` | 官方 BSP 用候选版本重新生成并构建 | The official BSPs regenerated and built with the candidates |

BSP 的硬件测试由各 BSP 的维护者自行安排。

Hardware testing of a BSP is arranged by its maintainers.

## 发布 / Publishing

各仓库的 master 只从 dev 合入。dev 向 master 的 PR 用 merge commit 合并，合并后把 dev 快进到
master，两条分支指向同一个提交。BSP 的 `xrobot.lock` 按模块的 master 解析，BSP dev 上的 CI 用
`--release-ref` 拒绝不在模块 dev 上的提交；squash 和 rebase 在 master 上产生 dev 没有的提交，
dev 也就无法快进到 master。所有新 tag 都是小写 `v` 加版本号，已有的大写 `V` tag 保留不动。

模块的 PR 同样用 merge commit 合并。功能分支并入 dev（随后随 dev 的快进进入 master）后，它的提交
成为这些分支的祖先，BSP 锁定在这些提交上的 lock 仍在模块的发布线上，`--frozen --release-ref` 门禁
自动通过，无需刷新 lock；只有模块以 squash、rebase 等改写历史的方式合并时，锁定的提交才不在发布线上，
按门禁报错给出的命令刷新 lock，例如 `xrobot setup --update <模块> --context-ref refs/heads/dev`。
引用上游分支的下游 PR 要等上游合并后手动重跑。

Each repository's master receives merges only from dev. A pull request from dev into master is
merged with a merge commit, and dev is then fast-forwarded to master, so both branches point at
the same commit. A BSP's `xrobot.lock` resolves against the master branches of its Modules, and
the CI on the BSP's dev uses `--release-ref` to refuse commits that are not on a Module's dev;
squash and rebase create commits on master that dev does not have, so dev cannot be
fast-forwarded to master. Every new tag is a lowercase `v` plus the version; the existing
uppercase `V` tags stay as they are.

Module pull requests are merged with merge commits as well. Once a feature branch is merged
into dev (and carried into master by the fast-forward), its commits are ancestors of those
branches: a lock locked on them stays on the Module's release line, and the
`--frozen --release-ref` gate passes without refreshing the lock. Only a merge by squash, rebase
or another history rewrite leaves the locked commit off the release line; refresh the lock with
the command the gate error prints, such as
`xrobot setup --update <Module> --context-ref refs/heads/dev`. A downstream pull request that
references the upstream branch is re-run manually after the upstream merge.

验收记录经 `tools/check_release.py` 核对通过后（见下一节），按以下顺序发布。每一步依赖的东西都在它之前就位：

1. LibXR：先在 master 上手动运行一次 “Build Docs Image” 工作流，并把 GHCR 上的 `libxr-docs`
   包设为公开（API 文档的部署任务拉取这个镜像）；然后从 dev 向 master 提交 PR 并合并，在合并
   提交上创建 GitHub Release，tag 为 `v` 加版本号（如 `v2.0.1`）。
2. xr-syntax 版本有变化时发布 xr-syntax。
3. CodeGenerator 和 XRobot 从 dev 合入 master，在 master 上创建 GitHub Release，tag 为 `v` 加版本号
   （如 `v1.0.0`），发布工作流随即构建并上传到 PyPI。tag 只标记提交，`pyproject.toml` 中必须已经
   是要发布的版本号。CodeGenerator 的发布工作流把 LibXR master 当时的提交写成默认检出的提交，
   所以这一步在 LibXR 合并之后。
4. XRobot 把 `v1` 移到同一个提交。模块 CI 通过 `module-ci.yml@v1`、各平台 BSP 的 CI 通过
   `bsp-stm32-ci.yml@v1`、`bsp-mspm0-ci.yml@v1`、`bsp-hpm-ci.yml@v1` 调用本仓库的共享工作流；共享工作流有不兼容的修改时改用 `v2`。`v1` 与 `v1.x.y` 使用轻量标签，不用 `git tag -a`，否则跨仓调用嵌套的 `./.github/workflows/bsp-ci.yml` 时 GitHub Actions 无法解析引用。
5. 各模块在 dev 上把 CI 改为调用 `module-ci.yml@v1`（删去指向 dev 的 `xrobot-ref`、`libxr-ref`、
   `dependency-ref`），再从 dev 合入 master；模块源（catalog）随后合入 master 并重新部署。
6. 各 BSP 在 dev 上把 LibXR 子模块更新到第 1 步合入的提交，CI 改为调用对应平台的共享工作流
   （`bsp-stm32-ci.yml@v1` / `bsp-mspm0-ci.yml@v1` / `bsp-hpm-ci.yml@v1`），按模块的 master 重新解析
   `xrobot.lock`，再从 dev 合入 master。BSP 的 master 推送由共享工作流打下一个补丁号 tag（首次为
   `v1.0.0`）并发布固件，合并提交已有 `v` tag 时由那个 tag 发布。模板仓库同样在 dev 上更新 LibXR 子模块，再从 dev 合入 master。
7. 文档网站从 dev 合入 master，`master` 的推送触发部署（Pages 的 `github-pages` 环境需允许 `master`）。
   VS Code 扩展从 dev 合入 master，在合并提交上推送 tag `v` 加版本号（与 `package.json` 一致），
   Release 工作流打包 `.vsix` 并创建 GitHub Release；扩展随后上架 VS Code Marketplace。

Once `tools/check_release.py` passes on the acceptance record (next section), the release follows
these steps in order; each step finds what it depends on already in place:

1. LibXR: run the "Build Docs Image" workflow once on master and make the `libxr-docs` package on
   GHCR public (the API documentation deployment pulls this image); then merge a pull request
   from dev into master and create a GitHub Release on the merge commit with the tag `v` plus
   the version (such as `v2.0.1`).
2. xr-syntax is published when its version changed.
3. CodeGenerator and XRobot merge dev into master; a GitHub Release on master with the tag `v`
   plus the version (such as `v1.0.0`) makes the publish workflow build the package and upload it
   to PyPI. The tag only marks the commit, so `pyproject.toml` must already carry the released
   version. The CodeGenerator publish workflow writes the commit LibXR master has at that moment as
   the default checkout, so this step comes after the LibXR merge.
4. XRobot moves `v1` to the same commit. Module CI calls this repository's shared workflows as
   `module-ci.yml@v1`, and BSP CI calls `bsp-stm32-ci.yml@v1`, `bsp-mspm0-ci.yml@v1`, or
   `bsp-hpm-ci.yml@v1`; an incompatible change to a shared workflow moves to `v2`. Use lightweight
   tags for `v1` and `v1.x.y` rather than `git tag -a`, or GitHub Actions cannot resolve the nested
   cross-repo `./.github/workflows/bsp-ci.yml` call.
5. Each Module switches its CI on dev to `module-ci.yml@v1` (dropping the `xrobot-ref`,
   `libxr-ref` and `dependency-ref` that point at dev) and then merges dev into master; the Module
   Sources (catalogs) then merge into master and are deployed again.
6. Each BSP updates its LibXR submodule on dev to the commit merged in step 1, switches its CI to its
   platform shared workflow (`bsp-stm32-ci.yml@v1`, `bsp-mspm0-ci.yml@v1`, or `bsp-hpm-ci.yml@v1`),
   resolves `xrobot.lock` again against the master branches of its Modules, and then merges dev into
   master. On the push to master of a BSP, the shared workflow tags the next patch version (`v1.0.0`
   for the first) and publishes the firmware; when the merge commit already has a `v` tag, that tag
   publishes it. The template repositories update their LibXR submodule on dev as well and then merge
   dev into master.
7. The documentation website merges dev into master, and the push to `master` deploys it (the
   `github-pages` environment of Pages has to allow `master`). The VS Code extension merges dev
   into master and pushes the tag `v` plus the version (matching `package.json`) on the merge
   commit; the Release workflow packages the `.vsix` and creates the GitHub Release, and the
   extension is then published to the VS Code Marketplace.

```sh
# Lightweight tag only (no `-a`), so nested `./.github/workflows/bsp-ci.yml` resolves across repos.
git tag -f v1 'v1.0.0^{commit}'
git push -f origin v1
```

## 验收记录 / Acceptance record

`tools/check_release.py` 比较维护者填写的验收记录与各候选仓库：

`tools/check_release.py` compares the acceptance record written by a maintainer with the
candidate checkouts:

```sh
python tools/check_release.py --libxr ../libxr --xrobot . \
  --codegen ../LibXR_CppCodeGenerator --record release-acceptance.json
```

```json
{
  "xr-syntax": "0.3.0",
  "repositories": {
    "libxr":   {"commit": "<40-hex>"},
    "xrobot":  {"commit": "<40-hex>", "version": "1.0.0"},
    "codegen": {"commit": "<40-hex>", "version": "6.0.0"}
  },
  "checks": {"automatic": "pass", "backends": "pass", "packages": "pass",
             "modules": "pass", "docs": "pass", "bsp": "pass"}
}
```

`tools/check_release.py` 只读取验收记录做核对，记录中的提交和结果由维护者填写。只有以下条件全部满足时核对才通过：每个仓库没有未提交的修改，且位于记录的提交；每个包 `pyproject.toml` 中的版本等于记录的版本；两个包都锁定记录中的 xr-syntax 版本；`automatic`、`backends`、`packages`、`docs` 填 `pass`，先发布三个核心仓库、延后第 5–6 步迁移时，`modules` 和 `bsp` 填 `"deferred: <原因>"`。构建、打 tag 和发布按上一节的步骤进行。

`tools/check_release.py` only reads and checks the acceptance record; a maintainer fills in the
commits and results. The check passes when every checkout is clean and at the recorded commit, each
package's `pyproject.toml` version equals the recorded version, both packages pin the recorded
xr-syntax version, `automatic`, `backends`, `packages`, and `docs` are `pass`, and `modules` and
`bsp` are `pass` or (when releasing the three core repositories before steps 5–6)
`"deferred: <reason>"`. Building, tagging and publishing follow the steps of the previous section.
