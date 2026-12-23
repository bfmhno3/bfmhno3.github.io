# Writing Posts and Series

How to structure a post under `src/content/posts/`, alone or as part of a series.

Precedence on conflict: `AGENTS.md` (front matter, punctuation, file names), then this file (structure), then [the voice skill](../.agents/skills/andrej-karpathy/SKILL.md). Code follows [code-style.md](code-style.md).

## Before drafting

1. Read the voice skill in full. A subagent that writes a post must be told to read the skill and this file.
2. Pick the shape: one question is a standalone post; a project that grows over several posts is a series.
3. Build the artifact first and run it. No artifact, no post.
4. Read existing posts with `mq`, never whole. Many exceed 80 KB.

```bash
cd src/content/posts
# Outline of a whole series
mq '.h(2) | to_text()' nix-by-firn-*.md
# Front matter of one post
mq '.yaml | to_text()' nix-by-firn-16-nixos-module-and-vm-test.md
# One section: what the previous part promised
mq -A 'section::section("下一篇") | section::bodies() | first()' pid-control-05-practical.md
# How a term was used before
mq -F grep --context 1 'select(contains("反算"))' pid-control-05-practical.md
```

Before writing part N, read the outline of the series, the opening and `下一篇` of part N-1, and any section that part N builds on. Nothing else. More selectors: "Querying Markdown with mq" in `AGENTS.md`.

## Voice

The skill defines the voice: first person, a real artifact, exact numbers, honest hedges, no recap. This site differs from it in these points:

| Skill | Here |
| --- | --- |
| Em dashes for rhythm | Never. Use a comma, colon, or parentheses |
| Shrug and unicode jokes | No emoji or kaomoji |
| Bold text as section header | Real `##` and `###` headings |
| Let the reader search for unknown terms | Explain a concept once, where it first appears; later parts link back to it |
| English phrases as style samples | Write natural Chinese. Do not translate the samples |

## Rules for every post

### Scope

- A post answers one question, and every section serves it. Keep a section only if the reader needs it to write the code or to understand the result. Reduce a related but unnecessary topic to one sentence and a link.
- The body has three to ten `##` sections, not counting fixed ones such as `环境`, `检查点`, `练习`, and `下一篇`. If it needs more, split the post first.
- A point is clear when the reader can read the code and predict what it does. Explain it once, with one example.
- Prose adds the reason and the mechanism. It does not restate what the code or the output already shows.

### Headings

- `##` and `###` only, as plain unnumbered text.
- A heading names a question, a claim, or the thing being built: `扩容：libstdc++ 每次翻倍`, not `扩容机制介绍`.

### Body sections

Default order inside a section: the problem, the smallest code or command that shows it, its output, the mechanism. Add a limit or a trap only when the reader is likely to hit it. State a surprise where it happens.

### Commands and output

A beginner compares their terminal with the page line by line. A missing line reads as a mistake they made, so keep commands and output complete.

- Show every command the reader has to run, in order, including `cd`, `mkdir`, and `git add`.
- Follow every command with its full output, without a `head`, `tail`, or `grep` that is there only to shorten it.
- A command that prints nothing needs no comment (`cd`, `mkdir`, `git add`). Say so only when the reader might take the silence for a failure: `这条命令没有输出，退出码是 0。`
- A short command and its output share one `text` block that starts with `$ `. A multi-line script goes in a `bash` block for copying, followed by a `text` block with the output.
- Name the values that differ on the reader's machine (paths, PIDs, hashes, times) the first time they appear, and again only where a difference could be mistaken for an error.
- When a step commonly fails, show the real error and its fix next to that step.
- Cut output only when it is both longer than about 200 lines and repetitive. Replace the cut with a line such as `...（省略 37 行，都是 ok）`, and keep the first and last lines.
- A summary table next to an output shows what the output does not: the winner, a ratio, a complexity. Compute ratios from the pasted output, and do not copy its raw values into the table.

The site collapses every code block of 15 lines or more to a preview, so length costs the reader nothing. Add `nocollapse` to the fence (`text nocollapse`) for output of up to about 40 lines that the reader must compare in full.

### Length

- Never drop a step, an output, or a needed explanation to meet a number. Cut topics instead, by the rules in [Scope](#scope).
- Only prose counts, not code or output. 4,000 to 10,000 Chinese characters is the normal range for a tutorial; shorter is fine for a small question.
- Above 10,000, check whether the post answers two independent questions. If it does, split it. Above 12,000, split unless every section belongs to one continuous build.

```bash
mq 'select(and(!.code, !.yaml))' post.md | rg -o '\p{Han}' | wc -l
```

### Where the complete code lives

The body shows the parts it explains and links to the rest. State the location once, in `环境`:

| Case | Location |
| --- | --- |
| The body already shows the whole program | The body. No Gist |
| Standalone post, flat files | GitHub Gist |
| Standalone post that needs directories, a build system, or tests | A repository with a SemVer tag |
| Series | A companion repository, one tag per part |

Gist procedure:

1. Put the final files in one directory, run them from there, paste that output, and check that the files contain no secrets or private paths.
2. Until the Gist exists, write `GIST_ID` and `GIST_REVISION` in the post's links and download commands. The post cannot be published in this state.
3. Show the owner the file list, the check results, and the command below, and wait for confirmation. A Gist is published under the owner's account.
4. Create it, then read its revision:

```bash
gh gist create --public --desc "<title> https://bfmhno3.github.io/posts/<slug>/" <files>
gh api gists/<id> --jq '.history[0].version'
```

5. Replace the placeholders. Link the pinned revision, `https://gist.github.com/bfmhno3/<id>/<revision>`, as a plain link: it works without JavaScript, and site search indexes it. The download command uses `https://gist.githubusercontent.com/bfmhno3/<id>/raw/<revision>/<file>`.
6. Run the post's commands in an empty directory, starting with the download, and confirm with `cmp` that the file equals the one from step 1. The output pasted in step 1 then stays.
7. After `gh gist edit`, rerun the post's commands, and update the output and the revision in the link.

### Several languages

- When the languages are equal alternatives (the same function in C, C++, and Rust; the same step in Bash and PowerShell), put them in a code group.
- When one language carries the derivation, explain that one in normal blocks first. Then add one group per function with the other languages.
- One group holds one function or one step, in the same tab order throughout the post.
- Text that applies to all tabs goes outside the group. A note about one language goes inside its tab. After the group, state what actually differs: ownership, sizes, error handling.
- Tabs hold alternatives only. A sequence of steps, or code and its output, stays in the normal flow.

Use rich groups with these attributes, so that choosing a language once switches every group:

````markdown
:::: code-group label="一步更新" sync="code-lang" persist="local"

::: code-tab label="C" value="c"

```c
/* ... */
```

:::

::: code-tab label="C++" value="cpp"

```cpp
// ...
```

:::

::: code-tab label="Rust" value="rust"

```rust
// ...
```

:::

::::
````

Keep the blank lines around the markers. The compact form `::: code-group labels=[...]` cannot synchronize; use it only for a single group in a post. More syntax: [code-groups.md](code-groups.md).

### Sources

End with `## 参考资料` when the post relies on external documents. Link primary sources, pinned to a version or commit where possible, and say in a few words what each one supports.

## Standalone post

1. **Opening**, no heading, one to three short paragraphs: the concrete question, what I built, and the most interesting number or output.
2. **`## 环境`**: versions, flags, hardware if it matters, how to get the code (Gist or repository), and the command that runs it.
3. **Body**: simplest working version first.
4. **Closing**: what I would try next, or what I still do not know. Not a recap. Give it a heading that says something.
5. **`## 参考资料`**.

```markdown
<具体问题，加上我做了什么、得到了什么结果。>

## 环境

<系统、工具和编译器版本、编译参数。>

代码在[这个 Gist](https://gist.github.com/bfmhno3/<id>/<revision>)，链接固定在本文使用的版本：

<下载、构建、运行的命令，以及完整输出。>

## <第一个问题或结论>

## <最后一个问题或结论>

## <下一步想试什么>

## 参考资料
```

## Series

### Naming and front matter

- File: `<topic>-by-<project>-NN-<subject>.md`, or `<topic>-NN-<subject>.md` without a project. `NN` has two digits and equals `seriesOrder`.
- `series` is the same string in every part. `category` is `Tutorial` for hands-on series and `Note` for course notes.
- `description`: at most two sentences: series and part number, what I did with which version, one measured result.
- One part answers one question and leaves the project in a state that builds and passes its checks.

### Every part

1. **Opening**, no heading: what was missing after the previous part, and the output that shows it now works.
2. **`> [!NOTE] 本篇检查点`**: the three one-sentence bullets of the template.
3. **`## 环境`**: only what differs from part 1. Omit the section when nothing differs.
4. **Body**: grow the code from its smallest version. Name the file before each block. When the reader copies a file instead of typing it, say so and why.
5. **`## 检查点`**: the command that verifies the whole part with its complete output, the comparison with the reference repository, then the commit and the version bump. Output already shown in the body is not repeated.
6. **`## 练习`**: two to four questions. A short answer goes in `<details><summary>参考答案</summary>`; a long one goes in the companion repository, linked at the part's tag.
7. **`## 下一篇`**: one paragraph: the problem this part leaves open and the link.

````markdown
<上一篇留下的缺口，和这一篇结束时的真实输出。>

> [!NOTE] 本篇检查点
> - 版本：[`v0.5.0`](https://github.com/bfmhno3/<project>/tree/v0.5.0)，相对上一篇的[全部改动](https://github.com/bfmhno3/<project>/compare/v0.4.0...v0.5.0)。
> - 前置：[第 4 篇](/posts/<slug>/)，需要 <具体概念>。
> - 还会再改的文件：<文件，或“没有”>。

## 环境

## <正文小节>

## 检查点

<整体验证的命令和完整输出，例如 `just ch05`。>

和参考仓库逐个文件对照：

```bash
git -C ~/<project>-ref fetch --tags
while read -r f; do
  diff <(git -C ~/<project>-ref show "v0.5.0:${f}") "${f}" && echo "same ${f}"
done < <(git -C ~/<project>-ref diff --name-only --diff-filter=d \
  v0.4.0 v0.5.0 -- ':!CHANGELOG.md')
```

<完整输出。>

提交，并给这一篇打上版本：

```bash
git add -A
git commit -m "feat(ch05): add the query parser"
cog bump --minor
```

<完整输出。>

## 练习

## 下一篇
````

Part 1 has no previous tag: list the files with `git -C ~/<project>-ref ls-tree -r --name-only v0.1.0` and link the tag without a comparison.

### Part 1 adds

- `## 这个系列怎么读`: what the finished project does, the map of parts (number, title, main content; published parts are links), and the conventions.
- `## 环境` in full: tool versions, installation with and without Nix, cloning the reference repository to `~/<project>-ref`, and creating the reader's own repository.
- `## 提交与版本`: Conventional Commits and SemVer in a few sentences each, `cog.toml`, `cog install-hook --all`, and the rule that part N is `v0.N.0`.

### The last part adds

- An index from feature to part.
- A closing section instead of `下一篇`: what I would do differently and where to go next.
- The `v1.0.0` bump.

### Variants

- **Algorithms in several languages** (like `kalman-filter`, `pid-control`): the body is `数学`, the reference implementation, the other languages in code groups, then `结果`.
- **Course notes** (like `linear-algebra`): replace `本篇检查点` with `本讲速览` (video, textbook section, prerequisite, one-sentence summary). No companion repository, `检查点`, or `练习`. Each script appears in full with its output.

## Companion repositories

### Layout

- `lab/chNN/`: the experiments of part N. A file whose name ends in `_fail` must exit non-zero.
- `just chNN` runs one part, `just lint` the formatters and linters, `just ci` everything. Use a Makefile only when `make` itself is the subject (Kbuild, for example).
- `flake.nix` and `flake.lock` pin the tools, including `just` and `cocogitto`.
- `README.md` states the repository's tags and commands. A new part follows them.
- Posts link files at a tag, `https://github.com/bfmhno3/<project>/blob/v0.5.0/<path>#L10-L42`, never at `main`.

### Commits and versions

Every commit follows Conventional Commits, in the repository and in the commands shown in a post. The scope is the part: `feat(ch05): ...`, `fix(ch05): ...`.

Versions follow SemVer and are created by [cocogitto](https://docs.cocogitto.io/), never by a bare `git tag`:

| Event | Command | Tag |
| --- | --- | --- |
| Part N is finished | `cog bump --minor` | `v0.N.0` |
| A fix while part N is the latest part | `cog bump --patch` | `v0.N.1` |
| The series is complete | `cog bump --major` | `v1.0.0` |

- Bump once per part, after `just ci` passes. Use `--minor` rather than `--auto`: a part is always one minor version, even if its commits are all `docs` or `fix`.
- Before `v1.0.0`, commit the README change that marks the series complete.
- A pushed tag never moves. After a patch release of the latest part, update the tag in that post.
- A bug found in an older part is fixed on `main` and ships in the next version. In the old post, set `updated`, correct the block, and add a `> [!WARNING] 勘误` that links the fixing commit.

`cog.toml`:

```toml
branch_whitelist = ["main"]
ignore_merge_commits = true
tag_prefix = "v"
pre_bump_hooks = ["just ci"]

[git_hooks.commit-msg]
script = """#!/bin/sh
exec cog verify --file "$1"
"""

[git_hooks.pre-push]
script = """#!/bin/sh
exec cog check
"""
```

If the project has a manifest with a version, add the command that updates it to `pre_bump_hooks`, for example `cargo set-version --workspace {{version}}`.

`cog bump` writes `CHANGELOG.md`, commits, and tags. It does not push. Show the owner what will be pushed and wait for confirmation, then run `git push origin main v0.N.0`. The repository must be public and the tag pushed before the post is published.

## Before publishing

- [ ] I ran every command in the post, in order, in a clean directory, and pasted the output unedited.
- [ ] Every section serves the one question of the post, and the body has at most ten `##` sections.
- [ ] No output is missing or shortened, and no prose restates it.
- [ ] The Gist or repository link is pinned and public, and no `GIST_ID` or `GIST_REVISION` is left.
- [ ] Equal alternatives are in code groups with the same labels, values, and order.
- [ ] The opening shows a concrete result, and the ending does not recap.
- [ ] Versions and numbers in the prose match the pasted output.
- [ ] Every external link returns 200. Check any other status by hand, since some sites reject `curl`:

```bash
mq '.link.url' post.md | rg '^https?://' | sort -u \
  | while read -r url; do
    printf '%s %s\n' \
      "$(curl -sSL -o /dev/null -w '%{http_code}' "${url}")" "${url}"
  done
```

- [ ] `pnpm check`, `pnpm type-check`, and `pnpm build` pass, and I looked at the page in `pnpm dev`.
