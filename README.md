# Plugin FLAE

Plugin dạy Claude Code và Codex cách build và kiểm tra Agent, Tool, Skill, Workforce trong [FLAE](https://app.heyflae.com), và dùng Brain của Workspace. Plugin chỉ có skill; kết nối tới Workspace được thêm riêng cho từng project.

Các skill `business-customer-care`, `business-marketing`, `business-operations`, `business-sales` và `designing-team` được chuyển thể từ [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), theo giấy phép Apache License 2.0 (`plugins/flae/LICENSE-APACHE-2.0.txt`).

Cách nhanh nhất: trong FLAE, mở **Cài đặt › AI clients**, mục **Cài plugin FLAE**, sao chép prompt và gửi cho client. Hoặc tự chạy lệnh trong thư mục gốc của project, với địa chỉ MCP và tên server (`flae-<id>`) ghi trên trang đó. Tên là `flae-` và 6 ký tự cuối trong id của Workspace.

**Claude Code**

```bash
claude plugin marketplace add vinh-heyflae/flae-plugin --scope project
claude plugin install flae@flae --scope project
claude mcp add --transport http --scope project flae-<id> https://api.heyflae.com/mcp/w/<workspace_id>
```

**Codex**

```bash
codex plugin marketplace add vinh-heyflae/flae-plugin
codex plugin add flae@flae
```

Rồi thêm vào `.codex/config.toml` của project:

```toml
[mcp_servers.flae-<id>]
url = "https://api.heyflae.com/mcp/w/<workspace_id>"
```

**Duyệt server (chỉ Claude Code):** mở lại Claude Code trong project và chọn **Use this MCP server**; câu trả lời được chọn sẵn là câu kia. Lỡ chọn câu đó thì chạy `claude mcp reset-project-choices` rồi mở lại Claude Code.

**Đăng nhập:** chạy `claude mcp login flae-<id>` hoặc `codex mcp login flae-<id>`, rồi bấm **Cho phép** trên trình duyệt. Sau đó mở phiên mới. Bạn cần role Builder hoặc Admin trong Workspace. Lần đầu mở project, Codex hỏi **Trust this folder?**: chọn **Trust and continue**, nếu không Codex bỏ qua `.codex/config.toml`.

**Ngắt kết nối:** trong FLAE, **Cài đặt › AI clients**, bấm **Thu hồi**. Đăng xuất trong Codex không ngắt kết nối.

---

# FLAE plugin

The plugin teaches Claude Code and Codex to build and check Agents, Tools, Skills and Workforces in [FLAE](https://app.heyflae.com), and to use the Workspace Brain. It holds skills only; the connection to a Workspace is added to each project.

The skills `business-customer-care`, `business-marketing`, `business-operations`, `business-sales` and `designing-team` are adapted from [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins), under the Apache License 2.0 (`plugins/flae/LICENSE-APACHE-2.0.txt`).

The quickest way: in FLAE, open **Settings › AI clients**, section **Install the FLAE plugin**, copy the prompt and send it to your client. Or run the commands yourself in the project root, with the MCP address and the server name (`flae-<id>`) shown on that page. The name is `flae-` and the last 6 characters of the Workspace's id.

**Claude Code**

```bash
claude plugin marketplace add vinh-heyflae/flae-plugin --scope project
claude plugin install flae@flae --scope project
claude mcp add --transport http --scope project flae-<id> https://api.heyflae.com/mcp/w/<workspace_id>
```

**Codex**

```bash
codex plugin marketplace add vinh-heyflae/flae-plugin
codex plugin add flae@flae
```

Then add this to the project's `.codex/config.toml`:

```toml
[mcp_servers.flae-<id>]
url = "https://api.heyflae.com/mcp/w/<workspace_id>"
```

**Approve the server (Claude Code only):** open Claude Code again in the project and choose **Use this MCP server**; the answer selected at first is the other one. If you chose that one, run `claude mcp reset-project-choices` and open Claude Code again.

**Sign in:** run `claude mcp login flae-<id>` or `codex mcp login flae-<id>`, then press **Allow** in the browser. After that, open a new session. You need the Builder or Admin role in the Workspace. When you first open a project, Codex asks **Trust this folder?**: choose **Trust and continue**, or Codex ignores `.codex/config.toml`.

**End a connection:** in FLAE, **Settings › AI clients**, press **Revoke**. Signing out in Codex does not end the connection.
