---
name: ucas-sep
description: Automate and inspect sep.ucas.ac.cn, the UCAS SEP portal, with Chrome DevTools. Use when the user asks to open SEP, wait for login, navigate SEP common systems or business menus, enter course selection, use the real course site/mooc.ucas.edu.cn, access literature download resources, inspect grades/courses/credits/student-status modules, troubleshoot SEP redirects/SSO, or safely operate UCAS academic-service pages.
---

# SEP UCAS DevTools

Use Chrome DevTools browser automation for SEP. SEP is an authenticated official academic portal with captcha, dynamic scripts, cross-domain SSO, popups, and user-specific menus; treat browser state as authoritative.

## Tooling

- Ensure Chrome DevTools browser-automation tools are available before operating authenticated SEP pages.
- Use browser/page tools for authenticated SEP work. Use raw HTTP only for public login-page inspection or for reading already-captured network responses.
- Keep the browser visible when the user needs to type credentials, captcha, SMS, QR, or identity verification.
- Use Chrome DevTools for SEP unless the user explicitly asks for another browser surface; this skill was built from Chrome DevTools behavior.

## Login

1. Open `https://sep.ucas.ac.cn/`.
2. Confirm title `SEP 教育业务接入平台`.
3. Let the user complete username, password, captcha, and any verification directly in Chrome unless they explicitly provide non-sensitive fields.
4. If filling non-sensitive fields, use visible controls `#userName1`, `#pwd1`, `#certCode1`, then click `#sb1`; do not submit `form#sepform` directly because `sepSubmit()` performs the hidden-field copy and RSA password encryption.
5. After login, expect `POST /slogin` then a redirect to `/appStoreStudent`.
6. Verify authentication from URL/title/visible portal content, not just click completion.

## State Log

Maintain a compact state log while working:

```text
SEP state:
- url:
- title:
- authenticated: yes/no/unknown
- active module:
- active frame:
- intended action:
- write action: yes/no
```

## Navigation Model

Read `references/sep-playbook.md` before navigating modules, using common systems, extracting records, handling frames/tables/downloads, or debugging redirects.

Use two authenticated menu sources:

- `POST /userCommonPic`: "常用系统" modal HTML. Parse `a[title][href]` and open the SEP `href` such as `/portal/site/524/2412`. This is the primary source for subsystem entry points.
- `POST /businessMenu`: left business-menu HTML. Parse link text for fine-grained functions such as `选课`, `我的课程`, `我的成绩`, `电子成绩单申请`.

For `/portal/site/...` links, use the SEP URL as the first hop and let SEP perform SSO. Do not cache final URLs containing `ticket`, `Identity`, `token`, `userinfo`, or session IDs.

Important routing rules:

- `课程网站` in 常用系统 currently lands on old `course.ucas.ac.cn`; mark it deprecated.
- Use `国科大在线` or direct `https://mooc.ucas.edu.cn/` as the real course website.
- Use `选课系统` to enter `xkcts.ucas.ac.cn:8443`.
- Use `文献下载` to enter `libywn.ucas.ac.cn/reader/`.
- Use `文献下载` to enter `https://libywn.ucas.ac.cn/reader/` (中国科学院大学 library proxy).

## CNKI Literature Access (via 文献下载 proxy)

The 文献下载 common system provides institutional proxy access to CNKI (中国知网). **Do not reimplement CNKI search, download, or detail extraction logic here.** Once the proxy entry is complete, delegate all CNKI operations to the existing skill family:

- `cnki-search` — keyword search with parsed results
- `cnki-advanced-search` — filtered search with field filters and source categories
- `cnki-download` — PDF/CAJ download from a detail page
- `cnki-paper-detail` — full metadata extraction from a detail page
- `cnki-parse-results` — parse the current search results page
- `cnki-navigate-pages` — paginate or re-sort search results
- `cnki-export` — export to Zotero or save RIS file
- `cnki-journal-search`, `cnki-journal-index`, `cnki-journal-toc` — journal browsing

**Proxy URL adaptation**: CNKI proxy hashes are encoded upstream hosts, not page/session paths. In a CNKI proxy page, prefer the proxy-injected `encodeHost(host)` helper to compute the URL prefix: `https://libywn.ucas.ac.cn/https/${encodeHost("kns.cnki.net")}` for search/detail/advanced search, `encodeHost("navi.cnki.net")` for journal navigation, `encodeHost("www.cnki.net")` for the CNKI home page, and `encodeHost("docdown.cnki.net")` for download service pages. Do not reuse the home-page hash for `kns8s/search`; it represents `www.cnki.net` and can return 404. If `encodeHost` is unavailable, extract the encoded host from an already working proxy-prefixed URL for the same upstream host. Use current proxy-prefixed result/detail/download URLs when available. All `evaluate_script` payloads, DOM selectors, and result formats from the CNKI skills work unchanged once the correct encoded host is used.

See `references/sep-playbook.md` § 中国知网 Proxy Adapter for the entry procedure, hash extraction, and per-skill URL mapping table.

## Interaction Rules

- Prefer visible link/button text and accessibility snapshots before CSS/XPath.
- After every click/navigation, inspect the current page list because SEP often opens new tabs.
- Check frames before concluding an element is missing.
- For tables, extract headers first and preserve official Chinese field names.
- For downloads, use the page's official button and verify the downloaded file exists and is non-empty.

## Safety

- Treat SEP and all linked UCAS systems as official academic systems.
- Read-only inspection may proceed after login.
- Before submitting, saving, deleting, paying, enrolling, withdrawing, evaluating, registering, booking, or changing records, summarize the exact pending action and ask for explicit user confirmation.
- Stop for captcha, SMS, QR, password reset, account binding, or identity verification and ask the user to complete it in the browser.
- Never expose persistent secrets, one-time tickets, bearer tokens, full cookies, or unnecessary personal information in final responses.
