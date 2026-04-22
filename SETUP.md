# 📘 Setup Guide — /build-page Skill

**Complete Standard Operating Procedure (SOP) for installing and using the `/build-page` Claude Code skill.**

---

## 🎯 What You Will Install

1. **Git** — version control software (required by Claude Code for local sessions)
2. **Claude Code** — Anthropic's AI coding assistant CLI
3. **/build-page skill** — custom skill for generating brand JSON pages

**Total time:** ~15 minutes

---

## 🪟 Windows Setup

### Part 1: Install Git

**Step 1.1** — Open your web browser and go to: https://git-scm.com/download/win

**Step 1.2** — Download the 64-bit installer.

**Step 1.3** — Open the downloaded file from your Downloads folder.

**Step 1.4** — If Windows asks "Do you want to allow this app to make changes?" → click **Yes**.

**Step 1.5** — Click **Next** through every screen (defaults are fine).

**Step 1.6** — Click **Install** at the end.

**Step 1.7** — Click **Finish**.

---

### Part 2: Install Claude Code

**Step 2.1** — Open **PowerShell**:
- Click the Windows icon (bottom-left)
- Type `powershell`
- Click **Windows PowerShell**

**Step 2.2** — Copy this command:
```powershell
irm https://claude.ai/install.ps1 | iex
```

**Step 2.3** — Right-click inside PowerShell to paste.

**Step 2.4** — Press **Enter**. Wait 1–2 minutes for installation.

**Step 2.5** — When you see "Installation complete!", close PowerShell.

---

### Part 3: Verify Claude Code Installation

**Step 3.1** — Open a **new** PowerShell window.

**Step 3.2** — Type:
```powershell
claude --version
```

**Step 3.3** — Expected output: a version number like `2.1.117 (Claude Code)` → ✅ Success

**If you see "claude is not recognized":**

1. Find where Claude was installed:
   ```powershell
   Get-ChildItem -Path $env:USERPROFILE -Filter claude.exe -Recurse -ErrorAction SilentlyContinue | Select-Object FullName
   ```

2. Add it to PATH (if path shows `.local\bin`):
   ```powershell
   [Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:USERPROFILE\.local\bin", "User")
   ```

3. Close PowerShell, open a fresh one, try `claude --version` again.

---

### Part 4: Configure Git Identity

**Step 4.1** — In PowerShell, set your name:
```powershell
git config --global user.name "Your Name"
```

**Step 4.2** — Set your email:
```powershell
git config --global user.email "your.email@example.com"
```

Any email works — this is only for local Git to label commits.

---

### Part 5: Install the /build-page Skill

**Step 5.1** — Copy this entire command:
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands"; Invoke-WebRequest -Uri "https://raw.githubusercontent.com/sajal-maker/build-page/main/build-page.md" -OutFile "$env:USERPROFILE\.claude\commands\build-page.md"
```

**Step 5.2** — Right-click in PowerShell to paste. Paste **only once**.

**Step 5.3** — Press **Enter** and wait for the prompt to return.

**Step 5.4** — Verify installation:
```powershell
dir $env:USERPROFILE\.claude\commands\build-page.md
```

**Step 5.5** — Expected output: `build-page.md` with size **33502** bytes → ✅ Success

---

### Part 6: Launch Claude Code

**Step 6.1** — In PowerShell, type:
```powershell
claude
```

**Step 6.2** — First time: pick a theme (press Enter for default).

**Step 6.3** — Log in when the browser opens.

**Step 6.4** — When asked to select a folder, pick:
- ✅ `C:\Users\<your-username>\Documents`
- ❌ Avoid `.claude`, `AppData`, or any system folder

---

### Part 7: Use the Skill

**Step 7.1** — Inside Claude Code, type:
```
/build-page
```

**Step 7.2** — Press **Enter**. The skill activates and asks how you'd like to start.

---

## 🍎 macOS / Linux Setup

### Part 1: Install Git

Open Terminal and run:
```bash
git --version
```

If already installed, skip to Part 2. If not:

- **macOS:** Install from https://git-scm.com/download/mac or run `xcode-select --install`
- **Linux:** `sudo apt install git` (Debian/Ubuntu) or `sudo dnf install git` (Fedora)

---

### Part 2: Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Close and reopen Terminal.

Verify:
```bash
claude --version
```

---

### Part 3: Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

### Part 4: Install the /build-page Skill

```bash
mkdir -p ~/.claude/commands && curl -o ~/.claude/commands/build-page.md https://raw.githubusercontent.com/sajal-maker/build-page/main/build-page.md
```

Verify:
```bash
ls ~/.claude/commands/build-page.md
```

---

### Part 5: Launch Claude Code

```bash
claude
```

Follow the setup prompts. When asked to pick a folder, use `~/Documents` or any normal project folder (not `.claude`).

---

### Part 6: Use the Skill

```
/build-page
```

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| `'git' is not recognized` | Install Git (Part 1), restart PowerShell |
| `'claude' is not recognized` | See "If you see..." section under Part 3 — add `.local\bin` to PATH |
| "Git is required for local sessions" | Install Git (Part 1) |
| "/build-page isn't a recognized command" | Restart Claude Code after installing the skill file |
| "This folder is inside a .claude directory" warning | Pick `Documents` or another normal folder instead |
| Install command pastes multiple times | Right-click once only, wait for prompt before pasting again |
| PowerShell shows `PS C:\Users\<username>>` error | You typed the prompt example literally — just type the command after the `>` symbol |

---

## 🔄 Updating the Skill

When the skill gets updated on GitHub, re-run the install command from Part 5 (Windows) or Part 4 (Mac/Linux). It will overwrite the old version.

---

## 📞 Getting Help

If you hit an error not covered above:

1. Take a screenshot of the full PowerShell/Terminal window
2. Share it with the team lead
3. Include the exact command you ran and any error messages

---

## ✅ Installation Checklist

- [ ] Git installed (`git --version` works)
- [ ] Claude Code installed (`claude --version` works)
- [ ] Git identity configured (name + email)
- [ ] `/build-page` skill file exists at `~/.claude/commands/build-page.md` (size 33502)
- [ ] Claude Code launches with `claude` command
- [ ] Selected a valid project folder (not `.claude`)
- [ ] `/build-page` command activates the skill

---

## 📝 What the /build-page Skill Does

It generates complete, copy-paste-ready JSON for storefront CMS layouts. Features:

- Auto-detects industry (Fashion, Food, Electronics, Jewelry, etc.)
- Suggests optimal section layouts based on industry
- Validates and self-heals JSON structure before output
- Supports 24 registry components (Nav, Footer, Banner, ProductList, etc.)
- Four input modes: reference URL / description / edit existing JSON / collection handles only

---

*Last updated: 2026-04-22*
