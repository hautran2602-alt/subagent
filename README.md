# Lexcom Subagents

Bộ sub-agent chuyên biệt cho các dự án Lexcom — tích hợp với Claude Code.

## Sub-agents

### `ui-master.md`

Chuyên gia UI/UX đẳng cấp cao nhất. Sử dụng cho mọi thay đổi UI để đảm bảo
chất lượng SaaS thương mại (Linear / Stripe / Vercel level).

**Bao gồm**:
- Triết lý cốt lõi (5 nguyên tắc: đơn giản, đồng bộ, khoa học, hiện đại, cảm xúc)
- Quy trình bắt buộc 3 bước (khảo sát → phân tích → fix)
- Checklist 13 mục verify trước khi báo done
- Design system: color semantic / spacing scale / border radius / typography / shadow
- Patterns chuẩn: modal / form / table / badge / dropdown / skeleton / toast / tooltip
- Z-index hierarchy, motion design, accessibility (a11y)
- Form validation, pagination & filter UX
- Modal UX deep
- 13 anti-patterns tuyệt đối tránh
- Format báo cáo done chuẩn

## Cách dùng

Copy file `ui-master.md` vào thư mục `.claude/agents/` của project Claude Code:

```bash
cd /path/to/your/project
mkdir -p .claude/agents
curl -O https://raw.githubusercontent.com/hautran2602-alt/subagent/main/ui-master.md
mv ui-master.md .claude/agents/
```

Hoặc clone toàn bộ repo:

```bash
git clone https://github.com/hautran2602-alt/subagent.git
cp subagent/ui-master.md /path/to/project/.claude/agents/
```

Sau khi copy xong, mở Claude Code trong project — agent `ui-master` sẽ tự động
được nhận diện và có thể gọi qua `/agents` hoặc tự động khi user yêu cầu sửa UI.
