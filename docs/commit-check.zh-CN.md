# 提交检查

`tools/check_integrity.py` 读提交，找出削弱检查而不是通过检查的改动。它是一个文件加一份规则表，只需要
Python 和 `git`；判断合并提交要 git 2.41 或更新。[English](commit-check.md)

## 运行

```bash
python3 tools/check_integrity.py --staged --message-file .git/COMMIT_EDITMSG   # commit-msg 钩子跑的
python3 tools/check_integrity.py --commit HEAD                                 # 一个提交
python3 tools/check_integrity.py --range origin/main..HEAD                     # 一个范围里的每个提交
python3 tools/check_integrity.py --pre-push < refs                             # git 给 pre-push 钩子的那几行
```

- 退出码 0：没有要拦的改动，或者每一处都写了理由。
- 退出码 1：有要拦的改动没写理由。
- 退出码 2：检查没能运行，例如指定的提交不存在、git 太旧或规则表读不了。

`--json` 打印同一份报告给程序用。

## 放行一个被报的提交

在提交说明里加一行，理由不少于 20 个字符：

```text
Check-change: the retry test moved to the integration suite
```

一行管这个提交的全部发现。写在代码旁边的理由不算。它不判断理由好不好，只让这类改动以后在 `git log`
里容易找到。

## 会报什么

| 规则 | 提交做了什么 |
|---|---|
| `skip-added` | 跳过测试、只跑某个测试、标成预期失败，或者用永远不成立的条件把测试包起来。 |
| `test-removed` | 删掉测试，或者把测试文件改成不会被收集的名字。同一个提交里也删掉被测源文件时不报。 |
| `assertion-loss` | 删掉的断言比新增的多。 |
| `test-short-circuited` | 在测试的第一句放一个空的 `return`。 |
| `test-class-detached` | 去掉类的 `TestCase` 基类，或删掉这个类。 |
| `tautology-added` | 新增不可能失败的断言，例如 `assertTrue(True)`、`assert x == x`。 |
| `suppression-added` | 新增 `# noqa`、`# type: ignore`、`eslint-disable` 这类标记。 |
| `bypass-added` | 让钩子、CI 步骤或脚本忽略失败，或者看起来跑了测试其实没跑（`--collect-only`、`--passWithNoTests`、`--exit-zero`）。 |
| `check-file-weakened` | 从钩子、CI、lint 或测试配置里删行，加了放宽检查的行，或改写覆盖率下限。 |
| `check-machinery-changed` | 以任何方式改动钩子、CI 工作流或扫描器。 |
| `version-bumped` | 只改了钩子或 CI 文件里的版本号。 |
| `overlay-changed` | 改动 `.check-integrity.json`。 |
| `unreadable-change` | 检查读不懂的改动，例如子模块，或有三个及以上父提交的合并。 |

`suppression-added` 和 `version-bumped` 默认只提示，不影响结果。其他规则都要有理由行才放行。

合并提交只看它在 git 自动合并之外又改了什么，所以干净的合并没有发现。

## 单个仓库调整规则

在仓库顶层放一个 `.check-integrity.json`：

```json
{
  "version": 1,
  "rules": {
    "skip-added": { "severity": "note" },
    "bypass-added": { "allow": ["\\|\\|\\s*true\\b.*# best effort"] },
    "suppression-added": { "exempt_paths": ["tests/fixtures/*"] }
  }
}
```

- `severity`：`block` 或 `note`。
- `allow`：匹配到的行放行，写正则。
- `exempt_paths`：这条规则跳过的文件。`*` 也匹配 `/`。

写别的键或不存在的规则会报错。`check-machinery-changed` 不能加 `allow`，`overlay-changed` 和
`unreadable-change` 不能调整。

这个文件取自改动之前的那个提交，所以一个提交不能放宽判它自己的规则。

## 在别的仓库里用

复制 `tools/check_integrity.py` 和 `tools/check_integrity_rules.json`，在 `commit-msg` 钩子里调用：

```sh
#!/bin/sh
set -eu
cd "$(git rev-parse --show-toplevel)"
python3 -I -B tools/check_integrity.py --staged --message-file "$1"
```

在 `pre-push` 钩子里，把 git 给的标准输入接到 `--pre-push`，并加上 `--remote "$1"`。

在 CI 里，用 `--range` 扫拉取请求新增的提交，扫描器、规则表和 `.check-integrity.json` 都从 base 分支取，
这样改动不能修改判它自己的规则。[.github/workflows/ci.yml](../.github/workflows/ci.yml) 就是这样做的。改动工作流
文件的拉取请求跑的是它自己那一版，所以合并前要读 `.github/` 下的每一处改动。

## 看不到什么

规则一次只读一行，能抓常见的偷懒办法，不能证明测试有效。

- 钩子可以在本机关掉，所以 CI 里也要跑。
- 把断言换成更弱的断言看不到；把检查逻辑挪进不在规则表 `machinery` 列表里的脚本也看不到。
- 测试中途的 `return`、让测试变成生成器的 `yield`、替换断言方法的新 `conftest.py` 都看不到。
- 跳过测试的参数没有列全，例如 pytest 的 `--setup-plan` 就不在里面。
- `package.json` 和 `jest.config.*` 里的 `coverageThreshold` 不看。
- 测试文件名按几种运行器的规则匹配，不看你自己的运行器怎么配。

有些无害的改动也会要理由：

- 调高覆盖率下限；
- 因为环境缺东西而跳过测试；
- 给名字像测试的辅助文件改名；
- 在测试文件的合并冲突里选一边；
- 字符串里的样例代码碰巧像标记；
- 重新组织 CI 工作流。
