---
name: mac-storage-cleanup
description: Analyze Mac disk usage and reclaim space safely. Use when user asks to clean up storage, free disk space, analyze what's taking space, or says "scan storage / clear caches / disk full". Optimized for developer machines (Xcode, React Native, Android, Node, Homebrew, Chrome).
---

# Mac Storage Cleanup

Recurring loop: **scan → categorize → propose → confirm → execute → recap**. Never silently delete. Always propose first, run after confirmation. Honor explicit "keep" instructions across the session.

## Step 1 — Scan (fast, parallel)

```bash
# Real disk picture (df is misleading on APFS — show the container)
df -h /
diskutil apfs list 2>/dev/null | head -80
tmutil listlocalsnapshots /

# Home directory hogs (including dotfiles)
du -sh ~/.[!.]* ~/* 2>/dev/null | sort -rh | head -25

# Library subdirs (caches, app data, dev tools)
du -sh ~/Library/Caches/* ~/Library/Application\ Support/* \
       ~/Library/Developer/* ~/Library/Containers/* 2>/dev/null | sort -rh | head -20

# Dev tool common hogs
du -sh ~/Library/Developer/Xcode/* ~/Library/Android/sdk/* \
       ~/.android/avd/* ~/.gradle/caches/* ~/.npm/* 2>/dev/null | sort -rh

# Projects, downloads, desktop
du -sh ~/Documents/* ~/Downloads/* ~/Desktop/* 2>/dev/null | sort -rh | head -15

# Outside-home hogs (resolves the "where's my 200GB" mystery)
du -sh /System/Volumes/Data/* /Applications/* /opt/homebrew/var/* 2>/dev/null | sort -rh | head -15
```

Run these in parallel. Report by tier (Step 2).

## Step 2 — Categorize every finding

### 🟢 Zero risk — permanent (regenerate from source)
- `~/Documents/**/android/app/build`, `**/android/app/.cxx` — Gradle/NDK build output
- `~/Documents/**/build`, `**/.next`, `**/dist`, `**/out` — frontend build output
- `~/*.hprof` — JVM/DataGrip/IntelliJ heap dumps from crashes
- `~/Library/Logs/*`, `~/Library/HTTPStorages/*`
- Duplicate files (names containing "copy", "(1)", "(2)")
- Installer files in Downloads (`.dmg`, `.pkg`, `.zip` of apps already installed)

### 🟢 Zero risk — caches that regrow during use
- Browser: `~/Library/Caches/Google` (Chrome), `~/Library/Caches/com.apple.Safari`
- Package: `~/Library/Caches/CocoaPods`, `~/.npm/_cacache`, `~/.gradle/caches`, `brew cleanup -s`
- Dev tools: `~/Library/Caches/JetBrains`, `~/Library/Caches/typescript`, `~/Library/Caches/dotslash`, `~/Library/Caches/ms-playwright-go`, `~/Library/Caches/com.postmanlabs.mac.ShipIt`
- Apple system: `~/Library/Application Support/com.apple.wallpaper/*`, `~/Library/Containers/com.apple.mediaanalysisd/Data/Library/Caches/*`, `~/Library/Containers/com.apple.CoreDevice.CoreDeviceService/Data/Library/Caches/AppInstallationBinaryDeltas`
- Xcode: `~/Library/Developer/Xcode/iOS DeviceSupport` (redownloads on device connect), `~/Library/Developer/Xcode/DerivedData/*` (rebuilds on next build), `xcrun simctl erase all` (simulators rebuild)

### 🟡 Low risk — old files/duplicates (propose individually)
- `~/Library/Developer/Xcode/Archives/*` — keep most-recent date folder by default
- Old version drafts/zips in Downloads or Desktop
- Old screen recordings (`Screen Recording *.mov`) in Desktop > 6 months old

### 🟡 Needs decision — build environment
- `~/.pyenv/versions/*`, `~/.nvm/versions/*`, `~/.rbenv/versions/*` — list, ask which to keep
- `~/Library/Android/sdk/ndk` — keep only if user does native C/C++ Android (NDK is ~5GB+)
- `~/Library/Android/sdk/build-tools` (multiple versions) — keep latest only
- `~/Library/Android/sdk/system-images` — only needed for emulators
- `~/.android/avd/*` — list emulators, ask which to keep

### 🔴 Always ask, never default-delete
- Chrome/Firefox/Safari profiles — contain bookmarks, passwords, cookies, history
- `/opt/homebrew/var/mysql`, `/opt/homebrew/var/postgresql@*`, `/opt/homebrew/var/mongodb` — local DB data
- `node_modules` across projects — reinstallable but slow
- Stray home-root projects (e.g. `~/some_project` with `.git/`) — could be in-progress work
- Camera dumps in `~/Documents` or `~/Pictures` (folders with `IMG_*`, `DSC_*`, `.MOV`, `.MP4` files) — confirm backup first
- Anything Xcode-related while Xcode is actively building (DerivedData will refill instantly)
- Apps the user has on Desktop or other non-standard locations (treat as intentional)

### ❌ Never touch
- `/System`, `/System/Library`, Preboot/Recovery/VM APFS volumes
- `~/Library/Keychains` (passwords)
- `~/Library/Mobile Documents` (iCloud Drive sync)
- macOS update snapshots (`com.apple.os.update-*`)
- `/private/var/vm/sleepimage` (auto-managed by macOS)
- Anything the user explicitly said to keep this or in a prior session (check memory)

## Step 3 — Propose

Present a NUMBERED checklist organized by tier. Always include:
- Per-item size
- Total per tier, labeled **(permanent)** or **(refills during use)**
- Warnings: if Xcode/Android Studio/builds detected running, note that caches will refill within minutes
- Honest cap: "If you keep building, the cache tier reclaim is temporary"

Ask for explicit go-ahead. Accept "all green", "tier 1+2", item numbers, or "skip N, N, N".

## Step 4 — Execute

After confirmation:
- Run independent deletes in parallel
- For sudo-required items (e.g. `/Library/Logs/CrashReporter`), call out the sudo prompt — user may decline
- Report each step briefly (one line per delete)
- End with `df -h /` and an honest recap (permanent freed vs cache freed, separately)

## Step 5 — Recap

- **Before → After** free space (use the disk container, not just `df`)
- **Permanent wins** vs **cache flushes** in separate totals (cache wins are misleading — they refill)
- **Skipped** per user instruction
- **Failed deletes** with likely cause (file locked → app running, permission → SIP, etc.)

## Hard guardrails

- If Xcode/Android Studio/`xcodebuild`/`gradle` process is running, WARN before clearing their caches
- Never delete `Xcode.app`, `Android Studio.app`, or any `/Applications/*.app` without explicit user confirmation, even if it's on the Desktop
- Never delete entries the user has previously asked to keep — re-check memory/conversation
- On `df` showing < 1 GB free, prioritize lasting wins over cache flushes (caches will refill before user notices)
- When the user just says "scan", do a fresh scan — don't reuse stale numbers from earlier in the conversation
- Always show `diskutil apfs list` because `df -h /` only reports the read-only system snapshot — the Data volume is where real usage lives

## Common surprises this skill should surface

1. **APFS volume confusion** — disk shows "228 GB" but is actually 245 GB across 5 volumes
2. **Hidden Library/Developer** — Xcode DerivedData often the #1 hog at 10-30 GB
3. **iOS Simulator runtimes** in `/Library/Developer/CoreSimulator` (system-wide, separate from per-user)
4. **Local databases** in `/opt/homebrew/var/mysql|postgresql|mongodb` — multi-GB
5. **Native Android build output** (`app/build`, `app/.cxx`) — single project can hide 10+ GB
6. **macOS update snapshots** lingering in Preboot volume — system-managed, leave alone
7. **Wallpaper cache** — dynamic wallpapers cache 1-4 GB of frames
8. **Chrome profile** — bookmarks/passwords/cookies sandwich with multi-GB browsing cache
