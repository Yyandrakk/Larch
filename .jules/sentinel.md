## 2025-02-15 - DOMPurify usage and custom protocol schemes
**Vulnerability:** XSS attack possible when evaluating `{@html renderMarkdown(user_input)}` directly.
**Learning:** `dompurify` strips custom protocol schemes by default. When wrapping strings with both `transformImageUrls` and `sanitizeHtml`, order is critical. `transformImageUrls` introduces `taiga-auth://` custom protocol scheme.
**Prevention:** Always evaluate `sanitizeHtml` BEFORE `transformImageUrls` to make sure we don't accidentally drop custom schemes.
