# Fix Visual — DONE

**状态**: ✅ 完成  
**Commit**: `7dd8d57 restore editorial visual`  
**时间**: 2026-05-27

## 执行内容

### 1. 标题字体 ✅
h1/h2 已使用 `display-1` / `display-2` 类 → Cormorant Garamond font-light，无需改动。

### 2. 背景 bone #F6F1E8 ✅
- "Why LashPlus" section `bg-cream` (#EDE4D3) → `bg-bone` (#F6F1E8)
- 其余页面本就是 bone，无纯白残留

### 3. 按钮规范 ✅
- `btn-primary`：黑底白字，hover → wine
- `btn-ghost`：黑色细描边
- Nav / Footer / InquiryForm 全部使用这两个类，无绿色 WhatsApp 或红色描边按钮残留

### 4. 胶囊 badge → eyebrow ✅
- "Most ordered" 标签：`bg-clay px-2 py-1` 圆角胶囊 → `eyebrow` 类（纯文本 uppercase small）

### 5. 浮动 WhatsApp ✅
- 无浮动 WhatsApp 按钮
- Inquiry section 内 WhatsApp 号码行已移除
- 联系方式统一在 Footer

### 6. B2B 文案 ✅
- "Factory Direct" "Trusted by Academies" 等文案完整保留
- Marquee、offering structure、FAQ 中 MOQ/academy 相关文案均在

## 验证

- `http://localhost:3000` dev server 正常运行
- 页面无 console 错误
- 截图: `/tmp/lashplus-full.png`, `/tmp/lashplus-v2-plain.png`
