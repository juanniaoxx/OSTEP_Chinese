# 操作系统：三个简单部分（OSTEP）· 中文译注

Remzi H. Arpaci-Dusseau 与 Andrea C. Arpaci-Dusseau 所著 *Operating Systems: Three Easy Pieces*（Version 1.00，2018）的全文中文译注，用 MkDocs + Material 排成一本可在浏览器里连续阅读的电子书。

> 译文仅供学习交流，原书版权归原作者与出版方所有，请勿用于商业用途。仓库中不包含原书 PDF。

## 本书

- **范围**：正文 40 章，按原书三卷编排——虚拟化（第 2、4–10、13–23 章）、并发（第 26–33 章）、持久化（第 36–45、48–50 章）。11 章对话体与 8 个附录未译。
- **规模**：40 章 · 314 节 · 约 35 万字 · 138 幅插图 · 21 张表格。
- **体例**：逐段对译，不删节、不概述；术语首次出现写作「中文（English）」，其后统一中文；示意图与表格图保留图片，代码图还原为可复制的代码块；原书的「参考文献」与「习题」一并保留（书目英文照录，说明句译中文）。
- 全书术语集中在术语表（`data/glossary.tsv`，128 条），正文不设章末词汇表。

## 本地预览

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

.venv/bin/python scripts/build_site.py   # 由 cN.md 生成章节页、目录、术语表、导航
.venv/bin/mkdocs serve                   # http://127.0.0.1:8000/
```

质量闸门：

```bash
.venv/bin/mkdocs build --strict           # 零警告
.venv/bin/python scripts/check_links.py   # 站内链接与锚点
```

## 目录结构

```text
cN.md                  第 N 章译文（40 个文件，仓库根目录）
book.yml               卷与章的注册表（唯一配置源）
mkdocs.yml             站点配置（nav 由构建脚本写入标记区间）
data/glossary.tsv      全书术语表（en / zh / 说明 / 章）
images/chNN/           各章插图
docs/
  index.md             封面页
  about.md             关于本书
  assets/              CSS、JS、字体、favicon
overrides/             Material 主题覆写（页头、404）
scripts/
  build_site.py        生成章节页、目录、术语表、导航，并同步插图
  check_links.py       站内链接与锚点检查
.github/workflows/     GitHub Pages 自动构建
```

`docs/chapters/`、`docs/images/`、`docs/contents.md`、`docs/glossary.md` 都是 `build_site.py` 的生成物，已在 `.gitignore` 中排除，构建时会自动重建。

## 发布到 GitHub Pages

1. 新建仓库，把本目录推到 `main`；
2. **改两处地址**：`mkdocs.yml` 的 `site_url`（如 `https://juanniaoxx.github.io/OSTEP_Chinese/`）与 `extra.repo`；`book.yml` 的 `site_url`、`repo` 同步改一下；
3. 仓库 Settings → Pages → Source 选 **GitHub Actions**；
4. 推送后 `.github/workflows/deploy.yml` 会自动构建并发布。

## 已知取舍

- **表格图**（如 4.3、4.4、31.4）按原书保留为图片，图内文字仍是英文原表；抽取失败的三处（2.2、2.4、49.4）改成了终端块或 Markdown 表。
- 原书的章内页码引用（「图 5.4（第 7 页）」）已去掉，避免与网页版页码混淆。
- 原书笔误（如 *Berkeley Systems Distribution*、*that's lot of*）照录未改，个别处加了译注。
- 代码块里的注释译成中文；标识符、系统调用、命令与系统名保留原文。

## 致谢

原书由 Remzi H. Arpaci-Dusseau 与 Andrea C. Arpaci-Dusseau 免费发布在 [ostep.org](https://ostep.org)。本译注的排版基于 MkDocs Material。