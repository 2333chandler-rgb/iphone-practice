name: Update Notes Index

on:
  push:
    branches: [main]
    paths:
      - 'notes/**/*.md'
      - '!notes/INDEX.md'
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-index:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Generate notes/INDEX.md
        run: |
          python3 - <<'EOF'
          import glob, os, subprocess

          files = sorted(
              p for p in glob.glob("notes/**/*.md", recursive=True)
              if os.path.normpath(p) != os.path.normpath("notes/INDEX.md")
          )

          lines = [
              "# 笔记索引",
              "",
              "由 GitHub Actions 自动汇总 `notes/` 下的 Markdown 笔记。",
              "",
              "| 文件 | 标题 | 最近更新 |",
              "| --- | --- | --- |",
          ]

          for path in files:
              title = os.path.basename(path)
              try:
                  with open(path, "r", encoding="utf-8") as f:
                      for raw in f:
                          s = raw.strip()
                          if s.startswith("#"):
                              title = s.lstrip("#").strip()
                              break
              except OSError:
                  pass

              date = subprocess.check_output(
                  ["git", "log", "-1", "--format=%cs", "--", path],
                  text=True
              ).strip() or "-"

              rel = path.replace("\\", "/")
              link = rel[len("notes/"):] if rel.startswith("notes/") else rel
              lines.append(f"| [{os.path.basename(path)}](./{link}) | {title} | {date} |")

          os.makedirs("notes", exist_ok=True)
          with open("notes/INDEX.md", "w", encoding="utf-8") as f:
              f.write("\n".join(lines) + "\n")
          EOF

      - name: Commit if changed
        run: |
          if git diff --quiet -- notes/INDEX.md; then
            echo "No changes to notes/INDEX.md"
            exit 0
          fi
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add notes/INDEX.md
          git commit -m "chore: 自动更新笔记索引 [skip ci]"
          git push
