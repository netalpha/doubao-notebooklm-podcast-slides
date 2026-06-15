---
name: doubao-notebooklm-podcast-slides
description: "Generate a source-grounded Chinese short-video slide package and Doubao AI podcast from a keyword or topic. Use when the user asks to start from a topic/keyword, research with NotebookLM, create a slide deck/PDF, export each slide as editable image assets, prepare a Doubao AI podcast prompt, or generate compliant dual-host Chinese podcast audio based on slides. Requires jacob-bd/notebooklm-mcp-cli for all NotebookLM operations and forbids fallback workflows when that package, NotebookLM auth, or Google/NotebookLM access is unavailable. Covers NotebookLM/nlm research and slide generation, slide image/PDF export, Doubao AI podcast prompting, and strict medical/science communication red lines."
---

# Doubao + NotebookLM Podcast Slides

## Purpose

Turn a keyword or topic into a reusable content package:

1. NotebookLM research notebook with imported sources.
2. Source-grounded Chinese slide deck.
3. Slide PDF plus one image per slide for editing.
4. Doubao AI podcast prompt based on the slides and compliance rules.
5. Doubao AI podcast generation workflow.

Use this skill as the orchestration layer. For NotebookLM operations, use only the `nlm` CLI or `notebooklm-mcp` server installed from `jacob-bd/notebooklm-mcp-cli`. For `.pptx` or PDF manipulation, use local document/PPTX/PDF skills as needed.

## Mandatory Dependency and No-Fallback Rule

Require `jacob-bd/notebooklm-mcp-cli` before running this skill. The package provides both `nlm` and `notebooklm-mcp`.

On a new Windows Codex machine, ensure these are available first:

- Python 3.11+.
- `uv` or another isolated Python tool installer.
- Git on `PATH`, because the required install source is a GitHub repository.
- A supported Chromium-family browser for `nlm login`.

Install or update it before continuing:

```shell
uv tool install "git+https://github.com/jacob-bd/notebooklm-mcp-cli.git"
# or, if already installed, refresh it from the required repository:
uv tool install --force "git+https://github.com/jacob-bd/notebooklm-mcp-cli.git"
```

If `uv` is unavailable, use an equivalent isolated Python tool installer that installs from `https://github.com/jacob-bd/notebooklm-mcp-cli`. After installation, verify both entry points:

```shell
nlm --help
notebooklm-mcp --help
```

Hard stop instead of falling back when any of these fail:

- `notebooklm-mcp-cli` cannot be installed or updated.
- `nlm` or `notebooklm-mcp` is unavailable after installation.
- `nlm login --check` and `nlm login` cannot authenticate.
- Google/NotebookLM cannot be reached because of network, proxy, region, account, or service errors.
- NotebookLM research, source import, slide creation, studio polling, or artifact download fails in a way that cannot be recovered through `nlm` or `notebooklm-mcp`.

Do not replace NotebookLM with generic web search, manual browser operation, another NotebookLM integration, another MCP server, local-only slide generation, fabricated sources, or a mock deck. Do not continue with partial/non-NotebookLM research because installation, authentication, Google access, or NotebookLM access is blocked. Browser automation remains allowed for Doubao only, not as a NotebookLM fallback.

## Inputs

Required:

- `topic`: keyword or topic.

Optional:

- Source URLs/files supplied by the user.
- Output directory. Default to the current workspace; if no workspace is obvious, use a platform-appropriate documents folder such as `~/Documents/notebooklm` on macOS/Linux or `%USERPROFILE%\Documents\notebooklm` on Windows.
- Audience/use case. Default: Douyin mid-form short video.
- Language. Default: Simplified Chinese.

## Workflow

### 1. Verify Required Package, Authenticate, and Create Notebook

Verify the required package entry points before any NotebookLM work:

macOS/Linux shell:

```shell
command -v nlm
command -v notebooklm-mcp
nlm --help >/dev/null
notebooklm-mcp --help >/dev/null
```

Windows PowerShell:

```powershell
Get-Command nlm
Get-Command notebooklm-mcp
nlm --help *> $null
notebooklm-mcp --help *> $null
```

If these checks fail, install or update `notebooklm-mcp-cli` as described above, then repeat the checks. If installation or verification still fails, stop and report the blocker; do not use any alternate NotebookLM path.

Check NotebookLM auth first:

```shell
nlm login --check || nlm login
```

On native Windows PowerShell, use:

```powershell
nlm login --check
if ($LASTEXITCODE -ne 0) { nlm login }
```

If running Codex inside WSL2 instead of native Windows, use `nlm login --wsl` when normal login cannot launch or control Windows Chrome.

If authentication fails, stop and report the blocker; do not use browser-based NotebookLM operations as a workaround.

Create a new notebook with the topic and timestamp:

```shell
nlm notebook create "<topic> - 抖音中视频PPT"
```

Capture the `notebook_id`.

### 2. Add or Discover Sources

If the user provided sources, import them directly:

```shell
nlm source add <notebook_id> --url "https://..."
nlm source add <notebook_id> --file "<absolute_path_to_source.pdf>" --wait
nlm source add <notebook_id> --text "..." --title "补充资料"
```

If only a topic is provided, run research:

```shell
nlm research start "<topic>" --notebook-id <notebook_id> --mode deep
nlm research status <notebook_id> --max-wait 300 --full
nlm research import <notebook_id> <task_id> --indices <trusted_indices> --timeout 600
```

Prefer reliable sources: peer-reviewed papers, PubMed/PMC, official clinical trial registries, official institutional pages, and authoritative technical references. Avoid importing weak commercial pages unless the user specifically wants them.

### 3. Generate Slides in NotebookLM

Read `references/prompt-pack.md` before generating slides. Use its slide focus prompt exactly as the base and fill in the topic. Keep the grounding rule:

`Use only uploaded sources. Do not invent statistics, quotes, examples, dosing, clinical conclusions, or treatment advice.`

Generate a detailed deck:

```shell
nlm slides create <notebook_id> --format detailed_deck --focus "<filled slide prompt>" --confirm
```

Poll until `completed`:

```shell
nlm studio status <notebook_id> --full
```

If the deck violates a hard requirement such as language or disclaimer, use `nlm slides revise <artifact_id> --slide ... --confirm` instead of regenerating from scratch.

### 4. Download PPTX and Export PDF + Slide Images

Download PPTX:

```shell
nlm download slide-deck <notebook_id> --output "<output_dir>/<safe_topic>_slides.pptx" --format pptx
```

Call `load_workspace_dependencies` in Codex Desktop when available and use the bundled Python path for scripts because it includes Pillow. If not available, use any Python with `Pillow` installed.

Run the bundled export script:

```shell
"<bundled_python_or_python3>" "<skill_dir>/scripts/export_deck_assets.py" --deck "<output_dir>/<safe_topic>_slides.pptx" --outdir "<output_dir>/<safe_topic>_assets" --topic "<topic>"
```

The script creates:

- `slides.pdf`: all slides as a PDF.
- `slides/slide_01.png`, `slide_02.png`, etc.
- `contact_sheet.jpg`: quick visual review sheet.
- `doubao_input.pdf`: first page with podcast requirements, followed by slide images.

Verify the output: slide count, file sizes, and contact sheet visual sanity. If slide text is not editable because NotebookLM exported page images, tell the user plainly and use the extracted PNGs as editable visual assets.

### 5. Prepare Doubao AI Podcast Prompt

Create a slide summary from the final slides. If the PPTX has no extractable text, inspect the slide images and write a concise 1-line summary per slide.

Generate the Doubao prompt:

```shell
"<bundled_python_or_python3>" "<skill_dir>/scripts/make_doubao_prompt.py" --topic "<topic>" --slide-summary "<path/to/slide_summary.md>" --out "<output_dir>/<safe_topic>_doubao_podcast_prompt.txt"
```

Read `references/prompt-pack.md` for the exact red lines. The prompt must require:

- Simplified Chinese.
- Dual male-host podcast.
- Casual chat style.
- Based on the slide deck.
- No distortion, exaggeration, fabricated data, dosing, indications, or treatment advice.
- Forbidden terms: `治愈`, `修复`, `解决`, `排毒`.
- Prefer neutral terms: `减缓病灶扩张`, `调节相关通路`, `源头干预`, `前沿探索`, `研究线索`, `临床观察指标`, `可能相关`, `仍需更多研究`.
- Exact ending sentence:
  `今天聊的都是实验室里的前沿探索，不构成任何诊疗建议，大家的具体情况一定要以主治医生的判断为准。`

### 6. Generate Podcast in Doubao

Use the Browser plugin/in-app browser if available.

1. Open `https://www.doubao.com/chat/`.
2. Make sure the user is logged in. If login is required, show the browser and ask the user to complete login.
3. Open `AI 播客`.
4. Prefer uploading `doubao_input.pdf` when browser upload is available.
5. If file upload automation is unavailable, paste the generated Doubao prompt into the AI podcast input.
6. Submit and wait for generation.

Important limitation: Codex in-app browser may not support saving browser downloads. If Doubao download is blocked, leave the generated podcast open in Doubao and provide the user with the conversation URL plus manual download instructions. If the environment exposes a normal Chrome/Network workflow, download the audio to the output directory.

### 7. Final Response

Return only the useful deliverables:

- NotebookLM notebook URL.
- Slide PDF path.
- Slide images directory path.
- Contact sheet path.
- PPTX path if generated.
- Doubao input PDF path.
- Doubao prompt path.
- Doubao conversation URL/audio path.
- Any limitation, especially if Doubao download could not be saved locally.

Keep medical/science outputs cautious. Do not imply clinical efficacy beyond the sources.

## Resource Files

- `references/prompt-pack.md`: default slide design prompt, medical/science communication rules, and Doubao podcast prompt template.
- `scripts/export_deck_assets.py`: extract slide images from NotebookLM PPTX and produce PDF/contact sheet/Doubao PDF.
- `scripts/make_doubao_prompt.py`: generate the Doubao AI podcast prompt from a topic and slide summary.
