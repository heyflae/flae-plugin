# Plugin FLAE

Plugin dạy Claude Code và Codex cách build và kiểm tra Agent, Tool, Skill, Workforce trong [FLAE](https://app.heyflae.com), và dùng Brain của Workspace. Plugin chỉ có skill; kết nối tới Workspace được thêm riêng cho từng project.

[English](README.en.md)

## Cài đặt

Cách nhanh nhất: trong FLAE, mở **Cài đặt › AI clients**, mục **Cài plugin FLAE**, sao chép prompt và gửi cho client. Hoặc tự chạy lệnh trong thư mục gốc của project, với địa chỉ MCP và tên server (`flae-<id>`) ghi trên trang đó. Tên là `flae-` và 6 ký tự cuối trong id của Workspace.

### Claude Code

```bash
claude plugin marketplace add heyflae/flae-plugin --scope project
claude plugin install flae@flae --scope project
claude mcp add --transport http --scope project flae-<id> https://api.heyflae.com/mcp/w/<workspace_id>
```

### Codex

```bash
codex plugin marketplace add heyflae/flae-plugin
codex plugin add flae@flae
```

Rồi thêm vào `.codex/config.toml` của project:

```toml
[mcp_servers.flae-<id>]
url = "https://api.heyflae.com/mcp/w/<workspace_id>"
```

### Sau khi cài

Để client bắt đầu từ skill của plugin, thêm đoạn này vào `AGENTS.md` của project. Với Claude Code, nếu project đã có `CLAUDE.md` thì thêm vào `CLAUDE.md`:

```markdown
## FLAE

This project works with FLAE over MCP. Use the skills of the FLAE plugin:
- Before you create, change, test or publish anything in FLAE, read `orchestrating-build`.
- Before you answer from the business's data, read `answering-with-data`; for how the company works, read `using-flae-brain`.
```

**Duyệt server (chỉ Claude Code):** mở lại Claude Code trong project và chọn **Use this MCP server**; câu trả lời được chọn sẵn là câu kia. Lỡ chọn câu đó thì chạy `claude mcp reset-project-choices` rồi mở lại Claude Code.

**Đăng nhập:** chạy `claude mcp login flae-<id>` hoặc `codex mcp login flae-<id>`, rồi bấm **Cho phép** trên trình duyệt. Sau đó mở phiên mới. Bạn cần role Builder hoặc Admin trong Workspace. Lần đầu mở project, Codex hỏi **Trust this folder?**: chọn **Trust and continue**, nếu không Codex bỏ qua `.codex/config.toml`.

**Ngắt kết nối:** trong FLAE, **Cài đặt › AI clients**, bấm **Thu hồi**. Đăng xuất trong Codex không ngắt kết nối.

## Có gì trong plugin

### Bắt đầu và lập kế hoạch

- [`orchestrating-build`](skills/orchestrating-build/SKILL.md): Đọc đầu tiên: dẫn một yêu cầu build từ nghiên cứu đến khi chạy
- [`researching-workspace`](skills/researching-workspace/SKILL.md): Xem Workspace đang có gì, FLAE làm được gì
- [`interviewing-user`](skills/interviewing-user/SKILL.md): Hỏi điều Workspace chưa trả lời được
- [`writing-plan`](skills/writing-plan/SKILL.md): Viết kế hoạch build
- [`designing-agents`](skills/designing-agents/SKILL.md): Chọn một Agent hay Workforce, chia việc
- [`designing-team`](skills/designing-team/SKILL.md): Thiết kế một đội cho nhiều công việc

### Build

- [`implementing-task`](skills/implementing-task/SKILL.md): Làm từng việc trong kế hoạch
- [`build-tool`](skills/build-tool/SKILL.md): Tạo và sửa Tool
- [`build-workspace-skill`](skills/build-workspace-skill/SKILL.md): Tạo và sửa Workspace Skill
- [`build-agent`](skills/build-agent/SKILL.md): Tạo và sửa Agent chat hoặc voice
- [`build-workforce`](skills/build-workforce/SKILL.md): Tạo và sửa Workforce

### Kiểm tra và đưa vào chạy

- [`build-eval-set`](skills/build-eval-set/SKILL.md): Tạo và chạy eval set
- [`review-quality-checks`](skills/review-quality-checks/SKILL.md): Đặt Check chất lượng cho Task thật
- [`final-review`](skills/final-review/SKILL.md): Kiểm tra lần cuối trước khi publish

### Dữ liệu và công việc hằng ngày

- [`using-flae-brain`](skills/using-flae-brain/SKILL.md): Dùng Brain của Workspace
- [`answering-with-data`](skills/answering-with-data/SKILL.md): Trả lời câu hỏi về đơn hàng, khách, doanh thu
- [`planning-big-task`](skills/planning-big-task/SKILL.md): Giao việc cho Agent, một việc hoặc cả danh sách
- [`writing-report`](skills/writing-report/SKILL.md): Viết báo cáo kết quả

### Kinh nghiệm kinh doanh

- [`business-sales`](skills/business-sales/SKILL.md): Bán hàng
- [`business-marketing`](skills/business-marketing/SKILL.md): Marketing
- [`business-customer-care`](skills/business-customer-care/SKILL.md): Chăm sóc khách hàng
- [`business-operations`](skills/business-operations/SKILL.md): Vận hành

## Giấy phép

Các skill `business-customer-care`, `business-marketing`, `business-operations`, `business-sales` và `designing-team` được chuyển thể từ [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), theo giấy phép Apache License 2.0 ([`LICENSE-APACHE-2.0.txt`](LICENSE-APACHE-2.0.txt)).
