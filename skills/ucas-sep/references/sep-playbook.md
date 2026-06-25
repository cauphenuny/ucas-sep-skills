# SEP UCAS Chrome DevTools Playbook

Use this reference after the `ucas-sep` skill triggers and the task involves login, common systems, business-menu navigation, frames, tables, downloads, course selection, grades, training plans, or redirect debugging.

## Chrome DevTools

If DevTools tools are not visible, call:

```text
tool_search query: chrome devtools
```

Use the exposed tools to list/select/open pages, inspect accessibility snapshots, monitor network requests, and read console messages. SEP frequently opens new tabs and cross-domain systems, so call `list_pages` after opening subsystem links.

## Login Facts

- Start URL: `https://sep.ucas.ac.cn/`
- Public page title: `SEP 教育业务接入平台`
- Visible login controls: `#userName1`, `#pwd1`, `#certCode1`, `#sb1`
- Captcha image: `#code[src="/changePic"]`; refresh calls `changeimg()`
- Actual form: `form#sepform[action="/slogin"][method="post"]`
- Hidden submitted fields: `#userName`, `#pwd`, `#loginFrom`, `#certCode`, `#sb`
- Login script: `sepSubmit()` copies visible fields, RSA-encrypts `#pwd1` with `JSEncrypt`, writes hidden `#pwd`, then submits `/slogin`
- Successful login observed as `POST /slogin` with `303`, then `GET /appStoreStudent`
- Logged-out protected links redirect to `/?loginFrom=<target>`

For captcha/MFA/SMS/QR/password reset, pause and ask the user to finish in Chrome.

## Authenticated Homepage

After login, expect:

- URL: `https://sep.ucas.ac.cn/appStoreStudent`
- Title: `SEP 教育业务接入平台`
- No homepage iframe observed in the validated flow; inspect frames again after entering modules
- Useful homepage APIs:
  - `POST /getTaskTip`: message reminder HTML
  - `POST /businessMenu`: left business-menu HTML
  - `POST /userCommonPic` or `/userCommonPic8`: common systems modal/workbench HTML
  - `GET /getCalendarList?year=<yyyy>&month=<m>`: calendar list
  - `POST /businessNotice`: business notices
  - `POST /activity`: activity feed

## Common Systems Pipeline

Use this for user requests like "进入选课系统", "打开文献下载", "看看常用系统", or "进入课程网站".

1. Ensure the user is authenticated on `/appStoreStudent`.
2. Open the "常用系统" modal if needed, or inspect the captured `POST /userCommonPic` response.
3. Parse anchors as `title -> href` from `a[title][href]`.
4. Open `https://sep.ucas.ac.cn` + `href`; do not open the final target directly unless the user explicitly asked to skip SEP SSO.
5. Wait until the URL leaves `/portal/site/...` or stabilizes.
6. Record final origin/title and whether extra login, error, or verification appears.
7. Never persist final URLs containing `ticket`, `Identity`, `token`, `userinfo`, or session IDs.

### Common System Entry Map

Observed from `POST /userCommonPic` on 2026-06-25. Use the SEP entry as the stable first hop.

| Title | SEP entry | Observed final route |
|---|---|---|
| 课程网站 | `/portal/site/16/801` | `course.ucas.ac.cn/portal` old Sakai course site; deprecated |
| 实景课堂 | `/portal/site/218/1252` | `v.ucas.ac.cn` |
| 奖助管理 | `/portal/site/282/1632` | `scholarship.ucas.ac.cn` |
| 校园支付 | `/portal/site/299/1727` | `pay.ucas.ac.cn/pay/index.html` |
| 文献下载 | `/portal/site/377/1994` | `libywn.ucas.ac.cn/reader/` |
| 网上办事大厅 | `/portal/site/416/2095` | `ehall.ucas.ac.cn/v2/site/index` |
| 本科学分清查 | `/portal/site/430/2120` | `bkxfqc.ucas.ac.cn` |
| 国科大在线 | `/portal/site/441/2142` | `mooc.ucas.edu.cn/portal`; real course website |
| 本科课程评价 | `/portal/site/453/2167` | `bkkcpj.ucas.ac.cn/#/dashboard` |
| 四六级报名 | `/portal/site/491/2279` | `newcet46.ucas.ac.cn/sepIndex` |
| 财务预算 | `/portal/site/496/2296` | `210.76.211.103/api/cas/login` |
| 研修间预约 | `/portal/site/515/2373` | `libyxj.ucas.ac.cn`; may show authcenter/system-error page |
| 选课系统 | `/portal/site/524/2412` | `xkcts.ucas.ac.cn:8443/notice/view/2` |
| 本科生学籍 | `/portal/site/289/1664` | `bkxj.ucas.ac.cn/bks/sso` |
| 校园生活缴费 | `/portal/site/311/1800` | `ucaspay.ucas.ac.cn` |
| 就业管理 | `/portal/site/405/2073` | `job.ucas.ac.cn` |
| 科研实践 | `/portal/site/513/2369` | `research.ucas.ac.cn` |
| 图书馆云打印 | `/portal/site/520/2382` | `libdy.ucas.ac.cn` |
| 危化品系统 | `/portal/site/528/2429` | `lab.ucas.ac.cn` |
| 果壳校园助手 | `/portal/site/527/2428` | `aide.ucas.ac.cn`; URL may include bearer token |
| 公共技术中心 | `/portal/site/536/2452` | `210.76.211.119/oauth/call.html` |
| 智慧后勤 | `/portal/site/543/2463` | `service.ucas.ac.cn/logistics/guideHome` |
| 毕业典礼信息登记 | `/portal/site/546/2469` | `bye.ucas.ac.cn/backend/notice/list` |
| AI实景课堂 | `/portal/site/548/2473` | `vresource.ucas.ac.cn/learn/` |
| 团委二课 | `/portal/site/567/2531` | `www.ek.ucas.edu.cn/dashboard` |
| 综合缴费平台 | `/portal/site/573/2542` | `cwsf.ucas.ac.cn/#/dashboard` |
| 正版软件 | `/portal/site/255/1443` | `ca.ucas.ac.cn/index/index/index.html` |

Course-site rule: if the user asks for "课程网站", clarify whether they mean the old Sakai `course.ucas.ac.cn` or the current course platform. Default to `国科大在线` / `https://mooc.ucas.edu.cn/` for the current course website.

## Business Menu Pipeline

Use `POST /businessMenu` or the visible left navigation for fine-grained student functions. It returns HTML, not JSON. Parse link text and `href`; most protected links are `/portal/site/...` with long tokenized paths.

Common observed labels:

- `课程学习`: `选课`, `我的课程`, `中期退课`, `我的成绩`, `我的学分`, `电子成绩单申请`, `课程网站`, `国科大在线`, `实景课堂`
- `学生事务`: `学籍信息查询`, `学籍信息变更`, `本科生登记表`, `银行卡维护`, `请销假`, `在学证明办理`

Use link text, not hardcoded long `/portal/site/...` paths, when the exact menu item is available.

## Subsystem Notes

### 选课系统

- Stable SEP entry: `/portal/site/524/2412`
- Final origin: `https://xkcts.ucas.ac.cn:8443`
- Observed landing: `notice-course selection system`, `/notice/view/2`
- Left menu includes `notice`, `optional courses`, `scores inquiry`, `evaluate the course`, `Apply for Transcript`, and lecture/course-credit items.
- Course enrollment, withdrawal, ranking, and save/submit are write actions. Inspect/search autonomously, but ask for confirmation before final selection, withdrawal, or submission.

### 文献下载

- Stable SEP entry: `/portal/site/377/1994`
- Final origin: `https://libywn.ucas.ac.cn/reader/`
- Page title observed: `中国科学院大学`
- It is a database/resource portal with search box `请输入数据库名称或简介关键词`.
- Resource visit links look like `/user/resource/visit?id=<id>`; detail links look like `/reader/detail/<id>`.
- Common resources include `中国知网`, `万方数据`, `Web of Science`, `Elsevier-SD`, `SpringerLink`, `ACM`, `ACS`, `Wiley`, `Science`, `ArXiv`.
- Opening a resource may go to a third-party provider or proxy. Do not claim download success unless a file is actually downloaded and verified.

### 国科大在线 / Real Course Website

- Stable SEP entry: `/portal/site/441/2142`
- Current course platform: `https://mooc.ucas.edu.cn/`
- The older `课程网站` common-system entry lands on `course.ucas.ac.cn` and should be treated as deprecated unless the user explicitly asks for it.

### 网上办事大厅

- Stable SEP entry: `/portal/site/416/2095`
- Final origin: `ehall.ucas.ac.cn`
- Forms here may create official requests. Inspect pages read-only until the user confirms submission.

### Payments and Fees

- `校园支付`, `校园生活缴费`, and `综合缴费平台` involve payment state.
- Never click final pay/confirm buttons without explicit confirmation.

## Frames, Popups, and Failures

Always inspect:

- Current URL and title
- `list_pages` for newly opened tabs
- Frame tree if selectors are missing
- Console errors and failed network requests when pages are blank or stuck

When a page appears broken:

- Check whether it is an SSO relay page with a one-time `ticket`
- Check whether it returned to an authcenter error page
- Check whether another tab became selected
- Retry only from the stable SEP `/portal/site/...` first hop

## Selectors

Prefer stable selectors in this order:

1. Visible link/button text
2. Accessibility role/name
3. Label text associated with input
4. Table headers plus row text
5. Stable `name`, `id`, or `data-*`
6. Short scoped CSS

Avoid brittle absolute XPath unless no practical alternative exists.

## Tables and Records

For grades, courses, credits, training plans, exam schedules, or student-status records:

1. Identify table headers first.
2. Extract rows as structured objects keyed by the official header names.
3. Preserve Chinese field names.
4. Check filters, tabs, pagination, semester selectors, and collapsed sections.
5. If exporting, verify file existence, size, and extension.

## Forms and Write Actions

Before filling:

- Inspect required fields, validation messages, disabled controls, and defaults.
- Record original values for fields that will change.
- Fill one logical section at a time and re-check validation.
- For custom dropdowns, click the widget, inspect options, select by visible text.

Before submitting/saving/paying/registering/booking/evaluating:

1. Summarize the target system, page, and exact values/actions.
2. Ask for explicit user confirmation.
3. Verify success from page text, row changes, confirmation pages, or downloaded files.

## Reporting

End with:

- Which SEP entry or subsystem was inspected
- Final URL origin/title, with sensitive tokens omitted
- What was completed or why it stopped
- Download path if any
- Any confirmation still needed

## 中国知网 Proxy Adapter (via 文献下载)

The SEP 文献下载 common system provides institutional proxy access to CNKI (中国知网). **Do not reimplement CNKI search, download, or detail extraction here.** This section documents only the proxy entry and URL adaptation. All CNKI operations delegate to the existing skill family: `cnki-search`, `cnki-advanced-search`, `cnki-download`, `cnki-paper-detail`, `cnki-parse-results`, `cnki-navigate-pages`, `cnki-export`, `cnki-journal-search`, `cnki-journal-index`, `cnki-journal-toc`.

### Encoded Host Rule

The `{hash}` segment in CNKI proxy URLs is an encoded upstream host, not a generic session hash:

```
https://libywn.ucas.ac.cn/https/{encoded_host}/{upstream_path}
```

In a loaded CNKI proxy page, WRAS injects helpers and metadata:

```
window.__wras_dest_host     // encoded host in the current proxy URL
window.__wras_dest_host_de  // decoded upstream host, e.g. kns.cnki.net
window.__wras_dest_protocol // http or https
encodeHost("kns.cnki.net")  // returns the encoded host for this proxy session
```

Observed CNKI host roles:

| Upstream host | Use |
|---|---|
| `www.cnki.net` | CNKI home page |
| `kns.cnki.net` | basic search, advanced search, results, paper detail |
| `navi.cnki.net` | journal / publication source navigation |
| `docdown.cnki.net` | original full-text download service |

Prefer computing the prefix inside a CNKI proxy page:

```
const proxyPrefix = (host) => `https://libywn.ucas.ac.cn/https/${encodeHost(host)}`;
const knsPrefix = proxyPrefix("kns.cnki.net");
const naviPrefix = proxyPrefix("navi.cnki.net");
```

If `encodeHost` is unavailable, extract the encoded host from a working proxy-prefixed URL for the same upstream host, or open the corresponding visible CNKI link and read `window.__wras_dest_host`.

### Entry & Proxy Host Extraction

1. From authenticated SEP, navigate to `https://sep.ucas.ac.cn/portal/site/377/1994` (文献下载)
2. Expect final URL: `https://libywn.ucas.ac.cn/reader/` (中国科学院大学)
3. Find and open the 中国知网 resource (visit link, typically `/user/resource/visit?id=2`)
4. After CNKI loads, note that this first encoded host is usually for `www.cnki.net` only:

```
location.href.match(/libywn\.ucas\.ac\.cn\/https\/([^/]+)/)[1]
```

Do not use this home-page encoded host for `kns.cnki.net` or `navi.cnki.net` URLs. Library proxy provides institutional access — CNKI login is not required.

### KNS Search Host Extraction

Do not reuse the CNKI home-page encoded host for `kns8s` URLs. It represents `www.cnki.net`; `/kns8s/search` belongs to `kns.cnki.net`.

Use this procedure before delegating to `cnki-search`, `cnki-parse-results`, `cnki-navigate-pages`, or any other `kns8s` operation:

1. Open any CNKI proxy page and compute:

```
const knsHost = encodeHost("kns.cnki.net");
```

2. Navigate to the desired KNS URL:

```
https://libywn.ucas.ac.cn/https/{knsHost}/kns8s/search
```

3. If `encodeHost` is not available, use the visible search path: fill the home-page search box (`#txt_SearchText` / `.search-input`), click the search button, wait for a results URL such as:

```
https://libywn.ucas.ac.cn/https/{knsHost}/kns8s/defaultresult/index?...&kw=...
```

Then extract `{knsHost}` with:

```
location.href.match(/libywn\.ucas\.ac\.cn\/https\/([^/]+)\/kns8s\//)[1]
```

4. Verify the page is valid before running the delegated skill script:

```
document.querySelector('input.search-input') && !document.body.innerText.includes('页面不存在')
```

The delegated `cnki-search` script works unchanged on the verified `kns8s` page: `input.search-input`, `input.search-btn`, `.pagerTitleCell`, `.countPageMark`, and `.result-table-list tbody tr` are present after the upstream host is correct.

### Delegating to CNKI Skills

All CNKI skills work through the proxy with one adaptation: **replace the upstream host with its encoded-host proxy prefix, not blindly with the home-page encoded host.** For `kns.cnki.net`, use `https://libywn.ucas.ac.cn/https/${encodeHost("kns.cnki.net")}`. For `navi.cnki.net`, use `https://libywn.ucas.ac.cn/https/${encodeHost("navi.cnki.net")}`. For paper detail and download URLs, prefer the current proxy-prefixed result URL returned by CNKI. All `evaluate_script` payloads, DOM selectors, and result formats are identical once the correct encoded host is used.

| Operation | Skill | Direct URL → Proxy URL |
|-----------|-------|------------------------|
| Keyword search | `cnki-search` | `https://kns.cnki.net/kns8s/search` → `https://libywn.ucas.ac.cn/https/{encodeHost("kns.cnki.net")}/kns8s/search` |
| Advanced search | `cnki-advanced-search` | `https://kns.cnki.net/kns/AdvSearch?...` → `https://libywn.ucas.ac.cn/https/{encodeHost("kns.cnki.net")}/kns/AdvSearch?...` |
| Parse search results | `cnki-parse-results` | No URL change needed (runs on current page) |
| Paginate results | `cnki-navigate-pages` | URL from search results already proxy-prefixed |
| Paper detail | `cnki-paper-detail` | Use the proxy-prefixed `kcms2/article/abstract?...` URL from the current results page |
| PDF/CAJ download | `cnki-download` | Use the proxy-prefixed detail or download URL from the current CNKI page |
| Export to Zotero/RIS | `cnki-export` | Use paper detail URL via proxy |
| Journal search | `cnki-journal-search` | `https://navi.cnki.net/knavi` → `https://libywn.ucas.ac.cn/https/{encodeHost("navi.cnki.net")}/knavi` |
| Journal index | `cnki-journal-index` | Use journal page URL via proxy |
| Journal TOC | `cnki-journal-toc` | Use journal TOC URL via proxy |

### Download Caveats

- Downloads through the proxy may take 5–15s. After clicking, a verify page may open in a new tab; the `cnki-download` skill handles this.
- Most theses default to CAJ format; journal articles usually offer PDF.
- If a captcha or CNKI login prompt appears, the proxy session may have expired — restart from the SEP 文献下载 entry.
