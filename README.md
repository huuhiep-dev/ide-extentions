# IDE Extensions

Đây là bộ extensions cá nhân tôi dùng cho **VSCode**. Chia sẻ để bạn nào quan tâm có thể tham khảo và cài theo nếu thấy phù hợp.

## Cài đặt

> Đảm bảo CLI `code` đã có trong PATH. Trong VSCode: `Ctrl/Cmd + Shift + P` → **Shell Command: Install 'code' command in PATH**.

**Windows (PowerShell):**
```powershell
./vs-code.ps1
```

**macOS / Linux (Bash):**
```bash
bash vs-code.ps1
```

**Cài thủ công 1 extension:**
```bash
code --install-extension <publisher.extension-id>
```

---

## Export extensions của bạn

Dùng các lệnh dưới đây để xuất danh sách extensions hiện tại trên máy ra file script (giống `vs-code.ps1`), tiện cho việc backup hoặc đồng bộ giữa các máy.

### VSCode
```bash
code --list-extensions | ForEach-Object { "code --install-extension $_" } > vs-code.ps1
```

Bash / Zsh:
```bash
code --list-extensions | sed 's/^/code --install-extension /' > vs-code.sh
```

### Cursor
```bash
cursor --list-extensions | ForEach-Object { "cursor --install-extension $_" } > cursor.ps1
```

Bash / Zsh:
```bash
cursor --list-extensions | sed 's/^/cursor --install-extension /' > cursor.sh
```

### Windsurf
```bash
windsurf --list-extensions | ForEach-Object { "windsurf --install-extension $_" } > windsurf.ps1
```

Bash / Zsh:
```bash
windsurf --list-extensions | sed 's/^/windsurf --install-extension /' > windsurf.sh
```

> Trên macOS/Linux nhớ `chmod +x <file>.sh` trước khi chạy.
