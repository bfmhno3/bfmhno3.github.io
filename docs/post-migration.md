# Migrating Old Posts

How to bring an existing post under `src/content/posts/` to the structure in [writing-style.md](writing-style.md). Read that file first; this one only maps old patterns to new ones. Temporary: delete it when every remaining hit of the checks below is a confirmed false positive.

## Procedure

1. Migrate one post at a time, in two commits: first the structure, then the quotes. Until the second commit, the whole post keeps straight quotes, including sentences you write or rewrite. This is a temporary exception to the quote rule in `AGENTS.md`; push both commits together.
2. Run the checks below on that post and confirm each hit by reading the section. They match text, so they report false positives (a `## ` comment inside a code block, for example) and miss variants.
3. Move code and output unchanged as long as they are correct. When a block needs new or longer output:
   - In a series, rerun the command at the tag the post links to, and paste the result.
   - A standalone post has no tag. Rerun the final source with the toolchain stated in `环境`, and take every output and number in the post from that run. A range over several runs says how many runs it covers.
   - When the old code is wrong or breaks [code-style.md](code-style.md), fix it before the rerun and tell the owner what changed. The fix, the new output, and the new numbers belong to the structure commit.
4. Before renaming a heading, find the links to its anchor:

```bash
rg -n '/posts/<slug>/#|\]\(#' src/content/posts
```

5. Keep the existing repository links and tags (`chNN`, `tutorial-v1`), and the `make` commands of those repositories. Published posts depend on them, so do not retag to SemVer or replace a Makefile with a justfile.

## Old patterns

| Old | New |
| --- | --- |
| Numbered or lettered headings: `## 1. ...`, `### 2.4 ...`, `## 一、...`, `### A. ...` | Remove the number or letter. Fix sentences that refer to it, such as `见 G 节` |
| `前言`, `引言` | Drop the heading; the text becomes the opening |
| `总结`, `写在最后` | Delete the recap. Keep a next step or an open question under a heading that names it |
| `让我意外的事` and variants | Move each item to the section where it happens. Delete it if that section already says it |
| `跑一遍`, `本篇文件`, `实验清单` | Merge into `## 检查点`: the command that verifies the whole part with its output, and the comparison with the reference repository. Delete the file inventory |
| `动手清单` | Delete. Each step already appears in the section that performs it |
| Long `本篇检查点` with file counts and feature lists | The three bullets of the template |
| `完整源码` in `<details>` or at the end | A link to the file at the post's tag. For a standalone post, a Gist |
| One heading per language for the same function | One code group per function |
| `head` or `tail` used only to shorten output | The full output |
| `下一篇` that repeats the results of this part | One paragraph: the open problem and the link |
| A map of the series outside part 1 | Delete. The site renders the series navigation |
| Straight `"` and `'` in Chinese prose | Curly quotes `“”` and `‘’`, in the whole post at once, so that no paragraph mixes both. Code keeps straight quotes |

## Checks

Run from `src/content/posts/`. Replace `.` or `*.md` with a file name to check one post.

```bash
# Numbered and lettered headings
rg -n '^#{2,3} ([0-9]+(\.[0-9]+)*[.、 ]|[A-Z]\.[0-9]* |[一二三四五六七八九十]+、)' .
# References to numbered or lettered sections
rg -n '([0-9A-Z]|第[一二三四五六七八九十]+) ?节([^点]|$)' .
# Introduction and recap headings
rg -n '^#{2,3} (前言|引言|总结|写在最后)$' .
# Collected surprises
rg -n '^#{2,3} .*让我意外的事' .
# Sections replaced by 检查点
rg -n '^#{2,3} (跑一遍.*|本篇文件|实验清单|动手清单)$' .
# Appended sources
rg -n '<summary>.*完整(源码|代码)' .
# One heading per language
rg -n '^#{2,4} (C|C\+\+|Rust|Python)( 实现)?$' .
# Shortened output
rg -n '^\$ .*\| *(head|tail)\b' .
# Straight quotes in Chinese prose
for f in *.md; do
  mq 'select(and(!.code, !.yaml))' "${f}" \
    | rg "\p{Han}[\"']|[\"']\p{Han}" | sed "s|^|${f}: |"
done
```

The rows for `本篇检查点`, `下一篇`, and the series map have no reliable pattern. Check them by reading. The reference check also reports sections of papers and books. The quote check also reports inline code and HTML attributes.
