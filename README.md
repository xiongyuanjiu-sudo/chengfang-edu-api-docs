# 乘方科技教务系统 API 文档

> 非官方文档。本文件以五邑大学（`jxgl.wyu.edu.cn`）为**参考实例**，基于实际请求抓包记录（HAR）与逆向整理而成。第 4~5 节（`/new/` 桌面端与 `/dev-api/appapi/` 移动端）在同代乘方科技教务系统中具有较高参考复用度；认证、学校标识、校区代码、风控与第 6 节（金智 Wisedu ehall）存在校际差异，跨校适配请先对照 [2.1 实例变量](#21-base-url-与实例变量) 与 [8. 附录：跨校适配检查清单](#8-附录跨校适配检查清单)。接口为厂商私有协议，**不保证稳定**，调用前请以实际抓包为准。
>
> 配套全量索引：学生桌面端 41 个叶子菜单、56 个接口的完整字段字典见 [docs/student-endpoints.md](docs/student-endpoints.md)，机器可读 schema 见 [schema/student-endpoints.json](schema/student-endpoints.json)。

## 目录

- [1. 系统拓扑与认证模型](#1-系统拓扑与认证模型)
- [2. 通用约定](#2-通用约定)
- [3. 认证接口](#3-认证接口)
- [4. 桌面端接口（/new/）](#4-桌面端接口new)
  - [4.1 菜单与桌面日历](#41-菜单与桌面日历)
  - [4.2 课表](#42-课表)
  - [4.3 成绩](#43-成绩)
  - [4.4 考试 / 考级 / 创新学分](#44-考试--考级--创新学分)
  - [4.5 通知](#45-通知)
  - [4.6 学籍](#46-学籍)
  - [4.7 学习计划与培养方案](#47-学习计划与培养方案)
  - [4.8 选课（xsxk）](#48-选课xsxk)
  - [4.9 评教 / 体测 / 请假 / 学业预警](#49-评教--体测--请假--学业预警)
  - [4.10 成绩更正（转换成绩）](#410-成绩更正转换成绩)
  - [4.11 文件下载 / 上传](#411-文件下载--上传)
  - [4.12 重修报名（bcbmxx）](#412-重修报名bcbmxx)
  - [4.13 学生端其余接口与字段字典](#413-学生端其余接口与字段字典)
- [5. 移动端接口（/dev-api/appapi/）](#5-移动端接口dev-api-appapi)
- [6. 出入校 / 场馆预约（ehall qljfwapp，金智 Wisedu 非乘方组件）](#6-出入校--场馆预约ehall-qljfwapp金智-wisedu-非乘方组件)
- [7. 附录：常用字段字典](#7-附录常用字段字典)
- [8. 附录：跨校适配检查清单](#8-附录跨校适配检查清单)

---

## 1. 系统拓扑与认证模型

```
浏览器 / 客户端
      │
      ▼
<authserver_host>      ──CAS 统一身份认证（登录页、验证码、票据下发）
      │  ST 票据
      ▼
<jxgl_host>            ──乘方科技教务系统（教学业务，/new/ 桌面端 + /dev-api/appapi/ 移动端）
      │
      ▼
<ehall_host>           ──一站式服务大厅（金智 Wisedu /qljfwapp/，非乘方教务组件）
```

- **桌面端**：CAS 登录后通过 Cookie 会话访问 `<jxgl_host>/new/...`。
- **移动端**：桌面会话基础上通过 `getIstoken` / `ssologin` 换取 `token`，后续请求携带 `token` 请求头访问 `/dev-api/appapi/...`。
- **ehall 应用**：用同一 CAS 账号登录 ehall，访问子系统 `index.do` 建立应用会话后调用流程/数据接口。

认证链的每一个环节都是 Cookie 与票据的接力，任何一环过期都需从登录页重新开始。

---

## 2. 通用约定

### 2.1 Base URL 与实例变量

文档后续示例统一使用占位符；对接其他乘方教务高校时，按实际抓包替换下表变量即可：

| 占位符 | 含义 | 参考实例（五邑大学） |
|---|---|---|
| `<authserver_host>` | 统一身份认证（CAS）域名 | `authserver.wyu.edu.cn` |
| `<jxgl_host>` | 乘方科技教务系统域名 | `jxgl.wyu.edu.cn` |
| `<ehall_host>` | 一站式大厅域名（金智 Wisedu，可选） | `ehall.wyu.edu.cn` |
| `<school_key>` | 选课 SPA 学校标识（`schoolKey`） | `WYU_` |
| `<campus_code>` | 默认校区代码（`xqdm` / `szxqdm`） | `00001` |
| `<xklxdm>` | 选课类型/批次代码 | 如 `02`（以选课入口页为准） |

| 系统 | 地址模板 |
|---|---|
| 统一身份认证 | `https://<authserver_host>` |
| 教务系统（桌面端） | `https://<jxgl_host>` |
| 教务系统（移动端） | `https://<jxgl_host>/dev-api/appapi` |
| 一站式大厅（独立系统） | `https://<ehall_host>` |

### 2.2 浏览器请求头模板

教务系统对请求头敏感，推荐至少携带：

```
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0.0.0 Safari/537.36
Accept: application/json, text/javascript, */*; q=0.01
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
X-Requested-With: XMLHttpRequest
Origin: https://<jxgl_host>
```

- 多数数据接口（`Datas` 系列）要求 `Referer` 为对应功能页面 URL，缺失或错误会被拒绝。
- 移动端接口需要 `Content-Type: application/json;charset=UTF-8` 与 `token` 请求头。
- ehall 接口需要 `Referer: https://<ehall_host>/qljfwapp/sys/lwWiseduCgyy/index.do` 与 `Origin: https://<ehall_host>`。

### 2.3 会话失效特征（SESSION_EXPIRED）

任意一项命中即视为会话失效，需要重新走登录流程：

- HTTP 状态码 `401` / `403`
- 响应体包含 `login-form` 或 `统一身份认证`（跳回登录页）
- JSON 响应 `code == -401`

### 2.4 WAF 拦截特征

任意一项命中即视为 IP 被封禁，应停止请求并冷却（实测冷却窗口 300 秒）：

- 响应体包含关键词：`禁止访问`、`防火墙`、`blocked`、`access denied`、`请求被拦截`
- HTTP `403` / `502` / `503` 且响应长度 < 200 字节
- 页面 `<title>` 含 `禁止` / `拦截` / `blocked`

> **防误判提示**：课表类 JSON 接口（如 `getBjCalendarWeekDatas`、`paginateQxkb`）的授课内容简介（`sknrjj`）等自由文本中可能出现「防火墙」等词汇。建议**先判断 `Content-Type` 是否为 JSON**，仅对非 JSON / HTML 响应执行 WAF 关键词检测。

### 2.5 账号冻结 / 锁定文案

登录失败时从响应页提取（不要盲目重试，会加重冻结）：

- `预计解冻时间：YYYY-MM-DD HH:MM:SS` —— 账号临时冻结
- `账号已锁定` —— 账号被锁定
- 含 `验证码` / `captcha` —— 需要验证码登录

### 2.6 请求节奏

- 同一用户相邻请求建议随机间隔 `0.55 ~ 1.0 秒`（实测安全区间）。
- 全校课表等连续翻页接口（如 `paginateQxkb`）页间建议至少间隔 `300 ms`，避免同秒内背靠背翻页触发 WAF 300 秒封禁。
- 选课/预约等高峰期接口勿并发直连，全局串行限速。
- 评教提交等写操作遇 `404` 直接报错，不要重试（避免触发 WAF）。

### 2.7 响应结构与客户端脱敏

- **常见响应容器**：
  - 分页表格：`{ "rows": [...], "total": n }`（绝大多数 `Datas` 接口）
  - 根级数组：`[...]`（如 `/new/xlxx/getDatesOfWeek`、`/new/pkrw/getJwbKc`、`/new/student/xskccj/cjbgDatas`）
  - 非分页业务对象：`{ "code": 0/-1, "message": "...", "data": ... }`
- **只读接口方法容忍**：本文档第 4 节按页面 JS 抓包标注 `POST` 的多个只读查询接口（如 `paginateXsksrw`、`xskjcj/datas`、`xscxxf/datas`、`jtcyxxDatas`、`xsjxjhDatas`、`skrwDatas`、`xstccj/datas`、`xsqjsq/datas`、`xsyjjcsq/datas`、`xlxx/getDatesOfWeek`），实测同样支持 `GET` 返回 `200`；建议仍以页面实际方法为准。
- **日志与缓存脱敏**：部分学生端接口会下发敏感命名字段（如 `sfzh`、`jtcylxdh`、`csrq`、`jtdz`），且并非所有字段都带 `*` 掩码（详见 [docs/student-endpoints.md §5](docs/student-endpoints.md#5-客户端日志与缓存脱敏提示)）。客户端应避免将原始响应体明文写入日志或缓存。

---

## 3. 认证接口

### 3.1 登录页获取（GET /authserver/login）

```
GET https://<authserver_host>/authserver/login?service=<urlencoded 目标服务地址>
```

从返回 HTML 中提取以下字段：

| 字段 | 提取方式 |
|---|---|
| `pwdEncryptSalt` | `<input id="pwdEncryptSalt" value="...">`，登录密码加密密钥 |
| `execution` | `<input name="execution" value="...">`，缺失时兜底 `e1s1` |
| `captchaSwitch` | 页面脚本中的 `captchaSwitch = "..."`，`"1"` = 图形验证码，`"2"` = 滑块验证码，空或缺失表示不明确 |

#### 3.1.1 验证码预检（GET /authserver/checkNeedCaptcha.htl）

登录提交前可先探测当前账号是否需要验证码：

```
GET https://<authserver_host>/authserver/checkNeedCaptcha.htl?username=<学号>&_=<毫秒时间戳>
```

响应 JSON：

```json
{ "isNeed": true }
```

- 仅当 `isNeed` 严格为布尔值 `true` 时视为需要验证码，结合登录页提取的 `captchaSwitch` 判定走图形验证码（`"1"`）还是滑块验证码（`"2"`）。
- 需先检查 WAF 拦截再解析 JSON，避免 IP 已封禁时误将探针失败当成无需验证码继续提交密码。

### 3.2 密码加密算法（AES-128-CBC）

```
明文 = 64 位随机字符(字符集: ABCD...wxyz 2345678) + 真实密码
key  = pwdEncryptSalt 的 UTF-8 字节
iv   = 16 位随机字符(同字符集) 的 UTF-8 字节
密文 = AES-CBC 加密(明文, PKCS7 padding)
提交 = base64(密文)
```

### 3.3 登录提交（POST /authserver/login）

```
POST https://<authserver_host>/authserver/login?service=<urlencoded>
Content-Type: application/x-www-form-urlencoded
Referer: <登录页 URL>
```

表单字段：

| 字段 | 说明 |
|---|---|
| `username` | 学号 / 工号 |
| `password` | 按 3.2 加密后的密文 |
| `cllt` | `userNameLogin` |
| `dllt` | `generalLogin` |
| `lt` | 空字符串 |
| `execution` | 3.1 提取的值 |
| `_eventId` | `submit` |
| `rmShown` | `1` |
| `captcha` | 可选，验证码登录时填写（见 3.5） |

**成功判定**：HTTP `302`，且 `Location` 非空；跟随重定向后响应不应再出现 `login-form` / `pwdEncryptSalt`（否则视为会话未建立）。失败时按 2.5 识别具体原因。

### 3.4 验证码图片（GET /authserver/getCaptcha.htl）

```
GET https://<authserver_host>/authserver/getCaptcha.htl?<毫秒时间戳>
```

- 返回 JPEG 图片（`Content-Type: image/jpeg`）。
- **必须先 GET 一次登录页**再请求验证码，验证码与当前会话 Cookie 绑定。
- 保存会话 Cookie 与验证码的关联，登录提交时携带同一 Cookie 与 `captcha` 字段。
- 验证码有效期约 180 秒。

### 3.5 教务系统会话建立（GET /new/ssoLogin）

登录提交 302 的 `Location` 即教务系统票据回调地址，跟随重定向即完成教务会话建立：

```
GET https://<jxgl_host>/new/ssoLogin?ticket=ST-xxxx
```

建立后设置 `Referer: https://<jxgl_host>/new/welcome.page`，可先访问 `GET /new/welcome.page` 验证会话（页面中 `userName: 'xxx'` 可用于提取姓名）。

### 3.6 会话校验（GET /new/desktop/getMenu）

见 [4.1 菜单](#41-菜单与桌面日历)，`code == -401` 表示会话失效。

### 3.7 移动端 token 获取

移动端接口不能直接用桌面会话 Cookie，需要额外换取 token：

**第一步：取 CAS 票据（service 指向 /app/）**

```
GET https://<authserver_host>/authserver/login?service=https%3A%2F%2F<jxgl_host>%2Fapp%2F
（allow_redirects=false）
从 Location 的 query 中取 ticket=ST-xxx
```

**第二步：尝试直接获取（GET /dev-api/appapi/getIstoken）**

```
GET https://<jxgl_host>/dev-api/appapi/getIstoken
```

若已存在 app 上下文，直接返回 `{"data": {"token": "..."}}` 或 `{"data": {"user": {"token": "..."}}}`。

**第三步：票据换 token（POST /dev-api/appapi/ssologin）**

```
POST https://<jxgl_host>/dev-api/appapi/ssologin
Content-Type: application/json;charset=UTF-8

{
  "ticket": "ST-xxx",
  "service": "https://<jxgl_host>/app/",
  "serverUrlPrefix": "https://<authserver_host>/authserver/serviceValidate",
  "wxCode": null,
  "appId": null
}
```

成功后 token 保存到会话，后续移动端请求头携带 `token`。

### 3.8 ehall 登录

```
GET https://<authserver_host>/authserver/login?service=<urlencoded ehall 登录地址>
```

其中 ehall 登录地址为：

```
https://<ehall_host>/login?portalService=https%3A%2F%2F<ehall_host>%2Findex.html%23%2F
```

提交方式同 3.3（同一表单），成功后跟随重定向，要求最终 URL 含 `<ehall_host>`。随后必须建立两个子系统会话（关键步骤，缺一不可）：

```
GET https://<ehall_host>/qljfwapp/sys/lwWiseduCgyy/index.do          （预约应用）
GET https://<ehall_host>/qljfwapp/sys/emapflow/tasks/startFlow.do   （流程引擎）
```

---

## 4. 桌面端接口（/new/）

> 以下接口均使用教务会话 Cookie；除注明外，数据接口 `Content-Type: application/x-www-form-urlencoded; charset=UTF-8` 并带 `X-Requested-With: XMLHttpRequest`。

### 4.1 菜单与桌面日历

#### 4.1.1 获取菜单结构

```
POST https://<jxgl_host>/new/desktop/getMenu
```

响应：

```json
{ "code": 0, "data": [ ... 菜单树 ... ], "message": "" }
```

`code == -401` 表示会话失效。该接口同时用于会话校验（见 3.6）。

#### 4.1.2 桌面日历（按日期课表）

```
POST https://<jxgl_host>/new/desktop/getCalendar
Referer: https://<jxgl_host>/new/desktop

d1=2026-09-01 00:00:00
d2=2026-09-02 00:00:00
```

响应为日历事件列表（可能含选课阶段等非课程事件，需过滤，见 4.2 过滤规则），行字段含 `qsrq`/`jsrq`（起止日期）、`kcmc`（课程名称）等。

### 4.2 课表

#### 4.2.1 周日期映射（学期周次 → 具体日期）

```
POST https://<jxgl_host>/new/xlxx/getDatesOfWeek

xnxqdm=202601
zc=5
```

响应：

```json
[
  { "xqmc": "1", "rq": "2026-09-01" },
  { "xqmc": "2", "rq": "2026-09-02" },
  ...
  { "xqmc": "7", "rq": "2026-09-07" }
]
```

`xqmc` 1-7 对应周一至周日。

#### 4.2.2 个人课表（周视图）

先访问页面建立上下文：

```
GET https://<jxgl_host>/new/student/xsgrkb/week.page?xnxqdm=202601&zc=5
```

再取数据：

```
POST https://<jxgl_host>/new/student/xsgrkb/getCalendarWeekDatas
Referer: <week.page 的完整 URL>

xnxqdm=202601
zc=5
d1=2026-09-06 00:00:00
d2=2026-09-13 00:00:00
```

参数说明：

| 参数 | 说明 |
|---|---|
| `xnxqdm` | 学期代码（如 `202601`） |
| `zc` | 学期周次 |
| `d1` / `d2` | FullCalendar 日历可视窗口（`YYYY-MM-DD HH:MM:SS`），不传则由服务端按周日期补齐 |

响应：`{ "code": 0, "data": [ ... 课程行 ... ] }`，`code < 0` 为失败。

课程行常用字段：

| 字段 | 含义 |
|---|---|
| `kcmc` | 课程名称 |
| `xq` | 星期几（1-7） |
| `jcdm` / `jcdm2` | 节次代码 |
| `jxcdmc` / `zdjxcdmc` | 教学场地名称 |
| `teaxms` / `teaxm` | 教师姓名 |
| `qssj` / `jssj` | 起止时间 |
| `qsrq` / `jsrq` | 起止日期 |

**过滤规则**：丢弃名含 `预选阶段`/`选课阶段`/`选课开始`/`选课结束`/`选课时间`/`报名阶段`/`退补选阶段` 的日历通知；且课程行必须至少含一个排课字段（`xq`/`jcdm`/`jcdm2`/`jxcdmc`/`zdjxcdmc`/`teaxms`/`teaxm`/`jssj`）。

#### 4.2.3 班级课表目录页（HTML 解析）

```
GET https://<jxgl_host>/new/student/xsgrkb/bjkb.page?xnxqdm=202601
Referer: https://<jxgl_host>/new/student/xsgrkb/main.page
```

返回 HTML 约 100 KB，页面 `<select>` 下拉框包含全量筛选字典：

| `<select>` 名称 | 含义 |
|---|---|
| `xnxqdm` | 学期列表 |
| `xsyxdm` | 院系列表 |
| `zydm` | 专业列表 |
| `rxnf` | 入学年份列表 |
| `bjdm` | 行政班列表（`option value` 为内部班级 ID，用于 4.2.5 查询） |

#### 4.2.4 院系 / 专业 / 班级级联筛选

```
POST https://<jxgl_host>/new/cascader/datas
Referer: https://<jxgl_host>/new/student/xsgrkb/bjkb.page

guid=<触发级联的字段: xqdm / xsyxdm / zydm / ksnd>
guids=xqdm,xsyxdm,zydm,ksnd,bjdm
xqdm=<campus_code>
xsyxdm=<院系 ID，空串表示不限>
xsyxdm.right=false
zydm=<专业 ID，空串表示不限>
zydm.right=false
ksnd=<入学年份，空串表示不限>
bjdm=
bjdm.right=false
```

响应 JSON 含筛选后的 `zydm`（专业）与 `bjdm`（班级）数组。未选中的过滤项需传空字符串而非省略字段。

#### 4.2.5 班级周课表

```
POST https://<jxgl_host>/new/student/xsgrkb/getBjCalendarWeekDatas
Referer: https://<jxgl_host>/new/student/xsgrkb/bjkb.page?xnxqdm=202601

xnxqdm=202601
szxqdm=<campus_code>
zc=5
xsyxdm=
zydm=
rxnf=<入学年份，可选>
bjdm=<行政班内部 ID>
d1=2026-09-06 00:00:00
d2=2026-09-13 00:00:00
```

- 实测只需传入 `xnxqdm`/`szxqdm`（校区代码 `<campus_code>`，参考值 `00001`）/`zc`/`bjdm`/`d1`/`d2`，`xsyxdm` 与 `zydm` 留空即可返回该班整周课表；整学期表格接口 `bjZthbDatas` 实测返回空 `rows`。
- 响应格式与 4.2.2 个人周课表一致，仅包含课程、教师、教室与合班信息，不含学生名单。

#### 4.2.6 全校课表（分页，可用于空教室计算）

```
POST https://<jxgl_host>/new/student/xsgrkb/paginateQxkb
Referer: https://<jxgl_host>/new/student/xsgrkb/qxkb.page?xnxqdm=202601&zc=&firstquery=true

xnxqdm=202601
xqdm=
jzwdm=
gnqdm=
rq=2026-09-07
jhlxdm=
zc=
xq=
jcdm=
kcdm=
teadm=
queryParams[primarySort]= dgksdm asc
page=1
rows=100
sort=kxh
order=asc
```

- 响应 `{ "rows": [...], "total": n }`，当单页返回条数小于 `rows` 或累计达到 `total` 时停止翻页。
- 单日全校排课通常需翻 6~12 页，**页间建议停顿 ≥ 300 ms**（见 2.6），且应先校验 `Content-Type` 为 JSON 再做 WAF 检测（见 2.4）。

### 4.3 成绩

#### 4.3.1 课程成绩

先访问页面：

```
GET https://<jxgl_host>/new/student/xskccj/main.page
```

再取数据：

```
GET https://<jxgl_host>/new/student/xskccj/kccjDatas?xnxqdm=&source=kccjlist&primarySort=cjdm desc&page=1&rows=500
```

响应 `{ "rows": [...], "total": n }`。成绩行常用字段：

| 字段 | 含义 |
|---|---|
| `kcrwdm` / `kcdm` | 课程任务代码 / 课程代码 |
| `kcmc` | 课程名称 |
| `xnxqdm` | 学期 |
| `zcj` | 总成绩（可能是百分制数字或 优秀/良好/中等/及格/不及格 五级制） |
| `zcjfs` | 总成绩分制 |
| `cjjd` | 绩点 |
| `cjdm` | 成绩代码（用于查询成绩分析单，见 4.3.2） |
| `kcflmc` / `kcdlmc` | 课程分类名称 / 课程类别名称 |
| `xf` | 学分 |
| `wpj` | 是否未评教（`1` = 未评教，成绩缺失） |

绩点换算规则（参考实例五邑大学本地计算口径，各校政策不同需自行核对）：百分制 `(分数 - 50) / 10`，上限 5.0 下限 0；五级制 优秀=4.5 / 良好=3.5 / 中等=2.5 / 及格=1.5 / 不及格、不合格=0.0；60 分以下 0。

#### 4.3.2 成绩分析单（HTML 页面）

```
GET https://<jxgl_host>/new/student/xskccj/kccjfxd.page?cjdm=<成绩代码>
Referer: https://<jxgl_host>/new/student/xskccj/kccjList.page
```

返回 HTML，含标题 `成绩分析单` 与一个表格（类型 / 名称 / 总人数 / 排名），通常 2 行：课程级 + 教学班级级。需用 HTML 解析提取。该接口建议加缓存（实测 TTL 5 分钟）避免频繁请求。

### 4.4 考试 / 考级 / 创新学分

#### 4.4.1 考试安排

```
POST https://<jxgl_host>/new/student/xsksrw/paginateXsksrw
```

无参数，直接返回 `{ "rows": [...], "total": n }`。

#### 4.4.2 考级成绩

```
POST https://<jxgl_host>/new/student/xskjcj/datas
```

无参数，直接返回 JSON。

#### 4.4.3 创新学分

先访问页面，再取数据：

```
GET  https://<jxgl_host>/new/student/xscxxf/main.page
POST https://<jxgl_host>/new/student/xscxxf/datas

page=1&rows=100&sort=sbxfdm&order=asc
```

### 4.5 通知

#### 4.5.1 未读计数

```
GET https://<jxgl_host>/new/notice/countNotice?_=<毫秒时间戳>
Referer: https://<jxgl_host>/new/welcome.page
```

响应：

```json
{
  "code": 0,
  "data": { "todo": 0, "read": 3, "notread": 2, "did": 0 },
  "message": ""
}
```

#### 4.5.2 未读通知列表

```
POST https://<jxgl_host>/new/notice/getNotRead
Referer: https://<jxgl_host>/new/welcome.page

page=1&rows=2000
```

响应 `{ "data": ..., "rows": [...], "total": n }`。通知行字段：

| 字段 | 含义 |
|---|---|
| `id` | 通知 ID（用于已读/清空操作） |
| `cjsj` | 创建时间 |
| `mode` / `type` | 通知类型 |
| `account` | 接收账号 |
| `isread` | 是否已读 |
| `msg` | 消息内容（JSON 字符串，需二次解析；解析失败取原文） |
| `lcdm` / `bs` | 流程代码 / 标识 |

#### 4.5.3 标记已读 / 清空

```
POST https://<jxgl_host>/new/notice/doRead      （或 doClear）
Referer: https://<jxgl_host>/new/notice/notice.page

ids=<逗号分隔的通知 ID，空表示全部>
type=1        （1-4 的类别值）
```

响应 `{ "code": 0, "message": "" }`；`code == -401` 为会话失效。`ids` 单个 ID 必须为纯数字，最多 2000 个。

### 4.6 学籍

#### 4.6.1 学籍信息（HTML 解析）

```
GET https://<jxgl_host>/new/student/xjkpxx/edit.page
```

返回 HTML 表单页，解析规则：

- 抓所有 `<input id="..." value="...">` 与 `<input name="..." value="...">` 字段（实测 57+ 个字段，如 `xm` 姓名、`xh` 学号、`xb` 性别、`csrq` 出生日期、`mz` 民族、`jg` 籍贯等；其中带 `name` 的 `input`/`select` 共 48 个，完整字段名见 [docs/student-endpoints.md](docs/student-endpoints.md)）
- 抓 `<select name="..."><option selected>` 选中项文本
- 抓 `<input type="radio" checked>` 选中项
- 学号在页面以 `<label>` 形式展示（`学号：<label>xxx</label>`），需单独提取
- 姓名字段缺失时可从 `GET /new/welcome.page` 的 `userName: 'xxx'` 兜底

#### 4.6.2 家庭成员

```
GET  https://<jxgl_host>/new/student/xjkpxx
POST https://<jxgl_host>/new/student/xjkpxx/jtcyxxDatas

sort=jtcydm&order=asc
```

响应 `{ "rows": [...], "total": n }`。

#### 4.6.3 在线人数

```
POST https://<jxgl_host>/new/login/getOnlineMembers
```

响应 `{ "data": <在线人数> }`。

### 4.7 学习计划与培养方案

#### 4.7.1 计划列表（培养方案 + 个人计划）

```
GET  https://<jxgl_host>/new/student/xsjxjh/main.page
POST https://<jxgl_host>/new/student/xsjxjh/xsjxjhDatas

page=1&rows=100&sort=jxjhbh&order=asc
```

#### 4.7.2 计划内课程

```
GET  https://<jxgl_host>/new/student/xsjxjh/jxjhkc.page?jxjhdm=<计划代码>
POST https://<jxgl_host>/new/student/xsjxjh/xsjxjhkcDatas?jxjhdm=<计划代码>

primarySort=+rwdm+asc&page=1&rows=200&sort=kkxqmc1&order=asc
```

#### 4.7.3 计划 vs 培养方案对比

```
GET  https://<jxgl_host>/new/student/xsjxjh/compare.page?jxjhdm=<计划代码>
POST https://<jxgl_host>/new/student/xsjxjh/jhkcCompareDatas

jxjhdm=<计划代码>&mbdm=<目标代码>&mblx=jh&primarySort=+trwdm+asc+&page=1&rows=200&sort=sxnxqxh1&order=asc
```

- 响应 `{ "rows": [...], "total": n }`，每行并排返回两份方案：`t*` 字段为目标方案（`mbdm`），`s*` 字段为本人计划（`jxjhdm`），某侧字段为空表示该方案无此课程。
- 大型培养方案可能超过 200 行，需持续递增 `page` 直到取满 `total` 或返回空页。

#### 4.7.4 全校培养方案目录（目标代码下拉）

```
POST https://<jxgl_host>/new/combo/j31Combo?mblx=jh
（空表单）
```

直接返回全校所有培养方案的 JSON 数组（无需翻页，实测 2000+ 条），可用于获取 4.7.3 对比接口所需的 `mbdm`。

### 4.8 选课（xsxk）

> 选课接口是独立的 SPA 应用，调用数据接口前必须完成一次「页面引导」建立上下文（同一会话同一 `xklxdm` 只需一次）：

```
GET  https://<jxgl_host>/new/student/xsxk/                          （选课入口总览）
GET  https://<jxgl_host>/xsxk.html?xklxdm=<类型代码>&bp=/&mode=list&schoolKey=<school_key>
GET  https://<jxgl_host>/xsxklistview.html?v=<毫秒时间戳>            （列表片段，Referer 为 xsxk.html）
```

其中 `schoolKey=<school_key>` 为学校标识（参考实例为 `WYU_`）；`xklxdm` 为选课类型代码（参考实例常见如 `02`，跨校请从入口页链接提取）。

以下数据接口统一请求头：

```
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest
Referer: https://<jxgl_host>/xsxk.html?xklxdm=<xklxdm>&bp=/&mode=list&schoolKey=<school_key>
```

#### 4.8.1 选课配置

```
POST https://<jxgl_host>/new/student/xsxk/xklx/<xklxdm>/config
（空表单）
```

#### 4.8.2 可选课程（分页 + 搜索）

```
POST https://<jxgl_host>/new/student/xsxk/xklx/<xklxdm>/kxkc

page=1&rows=50&sort=kcrwdm&order=asc
searchKey=<字段名>&searchValue=<关键字>     （可选）
```

#### 4.8.3 已选课程

```
POST https://<jxgl_host>/new/student/xsxk/xklx/<xklxdm>/yxkc

sort=kcrwdm&order=asc
```

#### 4.8.4 选课

```
POST https://<jxgl_host>/new/student/xsxk/xklx/<xklxdm>/add

kcrwdm=<课程任务代码>
kcmc=<课程名称>
qz=-1
hlct=0
```

#### 4.8.5 退选

```
POST https://<jxgl_host>/new/student/xsxk/xklx/<xklxdm>/cancel

jxbdm=<教学班代码>
kcrwdm=<课程任务代码>
kcmc=<课程名称>
```

#### 4.8.6 教学日历（HTML 解析，只读不选课）

```
GET https://<jxgl_host>/new/student/xsxk/jxrl?xnxqdm=<学期>&kcrwdm=<课程任务代码>
Referer: <xsxk.html 地址>
```

响应 HTML 内嵌 `data: [...]` 数组（定位方式：`data:` 起始到 `,columns:` 前），每行字段：

| 字段 | 含义 |
|---|---|
| `zc` | 周次（支持 `3-5`、`09,10` 等区间写法） |
| `xq` | 星期 |
| `jcdm2` / `jcdm` | 节次 |
| `qssj` / `jssj` | 开始 / 结束时间 |
| `zdjxcdmc` | 场地 |
| `teaxms` / `teaxm` | 教师 |

#### 4.8.7 个人上课任务列表

先访问查询页（可从中解析可选学期列表），再拉取分页数据：

```
GET  https://<jxgl_host>/new/student/xskcrw/find.page?xnxqdm=<学期，可空>
POST https://<jxgl_host>/new/student/xskcrw/skrwDatas
Referer: <find.page 的完整 URL>

xnxqdm=<学期>
kcdldm=<课程大类代码，可选>
kcfldm=<课程分类代码，可选>
kcmc=<课程名称关键字，可选>
page=1
rows=100
sort=kcrwdm,xdfsdm
order=asc
```

响应 `{ "rows": [...], "total": n }`。

#### 4.8.8 批量查询上课时间（只读）

```
GET https://<jxgl_host>/new/student/xsxk/sksj?kcrwdms=<逗号分隔的课程任务代码>&xnxqdm=<学期>
X-Requested-With: XMLHttpRequest
Referer: https://<jxgl_host>/new/student/bcbmxx/bcbmadd2.page
```

返回对应课程任务的上课时间排课行（JSON 数组或 `{ "rows": [...] }`），常用于重修/选课前做时间冲突检查。

### 4.9 评教 / 体测 / 请假 / 学业预警

#### 4.9.1 评教列表

```
GET  https://<jxgl_host>/new/student/teapj
POST https://<jxgl_host>/new/student/teapj/pjDatas

xnxqdm=<学期>&primarySort=+kcrwdm+asc&page=1&rows=100&sort=jkrq&order=asc
```

#### 4.9.2 提交评教

```
POST https://<jxgl_host>/new/student/teapj/pjSave
（表单数据为评教问卷内容）
```

注意：接口返回 `404` 表示评教接口已变更，直接报错不重试。

#### 4.9.3 体测成绩

```
GET  https://<jxgl_host>/new/student/xstccj
POST https://<jxgl_host>/new/student/xstccj/datas

page=1&rows=100&sort=xnxqdm&order=asc
```

#### 4.9.4 请假

列表：

```
GET  https://<jxgl_host>/new/student/xsqjsq
POST https://<jxgl_host>/new/student/xsqjsq/datas

page=1&rows=100&sort=k501.cjsj&order=desc
```

新增（参数为请假表单字段，含 `pk` 等上下文参数）：

```
POST https://<jxgl_host>/new/student/xsqjsq/add
（请假表单参数）
```

删除：

```
POST https://<jxgl_host>/new/student/xsqjsq/delete

action=2&pk=<请假记录 ID>
```

附件下载（请假附件）：

```
GET https://<jxgl_host>/new/download?filename=<文件路径>
```

#### 4.9.5 学业预警记录

```
GET  https://<jxgl_host>/new/student/xsyjjcsq/list.page
POST https://<jxgl_host>/new/student/xsyjjcsq/datas

page=1&rows=100&sort=xnxqdm&order=asc
```

响应 JSON `{ "rows": [...], "total": n }`（需校验 `Content-Type` 包含 `json`）。

### 4.10 成绩更正（转换成绩）

> 用于读取「课程转换」后的成绩（含未评教按 0 分处理的场景）。成绩转换菜单列表页表格接口为 `GET /new/student/xscjzgx/cjzgxList`（见 [docs/student-endpoints.md](docs/student-endpoints.md)），与下述 `xncjList` 职责不同。

```
GET  https://<jxgl_host>/new/student/xscjzgx/xncjzgx.page
POST https://<jxgl_host>/new/student/xscjzgx/xncjList

xnxqdm=<学期>&page=1&rows=200&sort=cjsj&order=asc
```

响应行注意事项：

- 行内**不含** `xnxqdm` / `cjjd` 字段，需按请求学期自行注入
- `zcj` 缺失或空字符串表示该行未出成绩（未评教），应按 0 分计入 GPA；`zcj == 0` 视为有效
- 未评教学科不在本接口返回中时，按 0 分处理

### 4.11 文件下载 / 上传

#### 4.11.1 上传

```
POST https://<jxgl_host>/new/upload/upload?ext=jpg,gif,png,bmp,jpeg,pdf,zip,rar
Content-Type: multipart/form-data; boundary=----<随机>

表单字段：id=WU_FILE_0, name=<文件名>, type=<MIME>, lastModifiedDate=(空), size=<字节数>
文件字段：file (filename=<文件名>, Content-Type=<MIME>)
```

返回 JSON（含文件路径，用于请假附件等场景）。

#### 4.11.2 下载

```
GET https://<jxgl_host>/new/download?filename=<文件路径>
```

返回文件二进制内容。

### 4.12 重修报名（bcbmxx）

> 调用以下接口前需先访问入口页 `GET https://<jxgl_host>/new/student/bcbmxx/` 建立重修模块上下文（页面下拉同时包含可选学期）。

#### 4.12.1 管理规定与报名资格检查

```
POST https://<jxgl_host>/new/student/bcbmxx/checkglgd
Referer: https://<jxgl_host>/new/student/bcbmxx/
（空表单）
```

响应 JSON 中 `code >= 0` 表示需阅读/确认管理规定。

```
GET https://<jxgl_host>/new/student/bcbmxx/xssfzx?isfzxsbm=1
Referer: https://<jxgl_host>/new/student/bcbmxx/
X-Requested-With: XMLHttpRequest
```

响应 JSON 中 `code >= 0` 表示当前允许重修报名；`code < 0` 时读取 `message` 作为不可报名原因。

#### 4.12.2 已报名记录列表

```
POST https://<jxgl_host>/new/student/bcbmxx/datas
Referer: https://<jxgl_host>/new/student/bcbmxx/

xnxqdm=<学期>&page=1&rows=100&sort=xsxm&order=desc
```

#### 4.12.3 可重修课程列表（第一步）

先访问第一步页面建立上下文，再查计划课程列表：

```
GET https://<jxgl_host>/new/student/bcbmxx/bcbmadd1.page?xnxqdm=<学期>&issqkk=0&isjzkbct=0&iskxq=0&xdfsdms=&yxkbctbl=100
Referer: https://<jxgl_host>/new/student/bcbmxx/

POST https://<jxgl_host>/new/student/bcbmxx/queryJhkcList
Referer: <上述 bcbmadd1.page 完整 URL>

maxXnxqdm=<学期>&xdfsdm=<修读方式代码，可空>&jhlx=&iskxq=0&cxbmfs=&gbxq=0&xnxqdm=&page=1&rows=100&sort=xnxqdm1,kcbh&order=asc
```

#### 4.12.4 单门课程可报校验

```
POST https://<jxgl_host>/new/student/bcbmxx/isAble
Referer: https://<jxgl_host>/new/student/bcbmxx/bcbmadd1.page

kcdm=<课程代码>&xnxqdm=<学期>&isjzkbct=0
```

#### 4.12.5 可选教学班列表（第二步）

先访问第二步页面（带入 4.12.3 返回的课程元数据），再查教学班：

```
GET https://<jxgl_host>/new/student/bcbmxx/bcbmadd2.page?zxs=<总学时>&xf=<学分>&kcdm=<课程代码>&kcptdm=<课程平台代码>&kkbmdm=<开课部门代码>&rwdm=<任务代码>&xqdm=<校区代码>&xqmc=<校区名称>&kcmc=<课程名称>&issqkk=0&isjzkbct=0&yxkbctbl=100&iskxq=0&xdfsdms=&xnxqdm=<学期>&maxXnxqdm=<学期>&cxbmfs=&cxbmfsmc=&zcj=<原成绩>&sffsx=<是否分数项>&gbxq=0&jzgb=0&zdxzfz=0
Referer: https://<jxgl_host>/new/student/bcbmxx/bcbmadd1.page

POST https://<jxgl_host>/new/student/bcbmxx/queryJxbList?xnxqdm=<学期>&kcdm=<课程代码>&kcptdm=<课程平台代码>&zxs=<总学时>&issqkk=0&iskxq=0&kkbmdm=<开课部门代码>&jzgb=0
Referer: <上述 bcbmadd2.page 响应 URL>

page=1&rows=100&sort=rwdm&order=asc
```

> 可配合 4.8.8 `GET /new/student/xsxk/sksj` 查询各教学班的具体上课时间。

#### 4.12.6 提交重修报名

```
POST https://<jxgl_host>/new/student/bcbmxx/selectedJxb
Referer: https://<jxgl_host>/new/student/bcbmxx/bcbmadd2.page

xnxqdm=<学期>&jxbdm=<教学班代码>&kcrwdm=<课程任务代码>&rwdm=<任务代码>&kcmc=<课程名称>&kcdm=<课程代码>&zxs=<总学时>&xf=<学分>
```

#### 4.12.7 退选重修

```
POST https://<jxgl_host>/new/student/bcbmxx/unSelected
Referer: https://<jxgl_host>/new/student/bcbmxx/

xid=<已报名记录行 ID>&lx=<类型标识>
```

### 4.13 学生端其余接口与字段字典

除 4.1~4.12 已给出完整请求流程的接口外，学生桌面端（`/new/`）其余菜单的 **39 个接口**（含补考报名、考级报名、学籍变动、免听/免修/缓考申请、选退申请、缴费记录、考勤明细、竞赛报名、大创项目、实习见习、问卷调查、反馈附议、教师评选、操作日志等）及主文档已收录接口的**完整后端响应字段与前端列定义**已统一整理至：

- [docs/student-endpoints.md](docs/student-endpoints.md)：41 个叶子菜单覆盖表、56 个接口摘要索引、按模块字段字典（含推荐 `Referer` 与前端隐藏列标注）、脱敏提醒
- [schema/student-endpoints.json](schema/student-endpoints.json)：同源轻量机器可读 JSON schema（不含真实业务值）

其中除本文档已展开的 17 个接口外，另有 7 个在默认无参采样下已直接返回非空字段：

| 接口路径 | 模块 | 推荐 `Referer` | 响应容器 | 返回字段数 |
|---|---|---|---|---:|
| `/new/student/xsbkbmxx/datas` | 补考报名 | `/new/student/xsbkbmxx/xsbkbmlist.page` | `rows_list` | 36 |
| `/new/student/xsxjydsq/datas` | 学籍变动 | `/new/student/xsxjydsq/` | `rows_list` | 32 |
| `/new/student/xsmtsq/datas` | 免听申请 | `/new/student/xsmtsq/xsmtsqlist.page` | `rows_list` | 20 |
| `/new/student/xskjbm/datas` | 考级报名 | `/new/student/xskjbm/` | `rows_list` | 19 |
| `/new/student/xsgrkb/zthbDatas` | 课表查询（整学期汇总） | `/new/student/xsgrkb/week.page` | — | 16 |
| `/new/student/xsxqzccx/datas` | 学期注册 | `/new/student/xsxqzccx/list.page` | `rows_list` | 5 |
| `/new/pkrw/getJwbKc` | 课表查询（教务班课程） | `/new/student/xsgrkb/jwbkb.page` | `root_list` | 2 |

已知边界说明：
- `/new/student/xsxk/`：非选课开放期间无可用批次链接。
- `/new/student/xsyxteapx/listTeaxx`：返回 HTML 教师卡片片段而非 JSON，需先选定学期（无参 `GET` 返回 `500`）。
- `/new/student/xsczrz/datas`：默认无参查询易超时，不建议高频或并发请求。

---

## 5. 移动端接口（/dev-api/appapi/）

统一约定：

```
Base: https://<jxgl_host>/dev-api/appapi
请求头: Content-Type: application/json;charset=UTF-8
       token: <3.7 获取的移动端 token>
       X-Requested-With: XMLHttpRequest
会话失效: 响应 code 为 401 或 -401
```

### 5.1 绩点（GPA）

```
POST https://<jxgl_host>/dev-api/appapi/Studentcj/cjjdDatas

{ "ckfs": "1", "ckjh": "01" }
```

`ckfs`：`1` = 按学期、`2` = 按学年、`3` = 按总评。

### 5.2 加权成绩

```
POST https://<jxgl_host>/dev-api/appapi/Studentcj/cjxfcjDatas

{ "ckfs": "1", "ckjh": "01" }
```

`ckfs` 取值同 5.1。

### 5.3 学分分布（按课程类别）

```
POST https://<jxgl_host>/dev-api/appapi/Studentcj/kcdlxfDatas

{}
```

### 5.4 学分分布（按修读方式）

```
POST https://<jxgl_host>/dev-api/appapi/Studentcj/xdfsxfDatas

{}
```

### 5.5 学业情况（培养进度）

```
GET https://<jxgl_host>/dev-api/appapi/Studentxxqk/xxqkdatas
```

### 5.6 触发学业计算（服务端）

```
GET https://<jxgl_host>/dev-api/appapi/Studentxxqk/calculate
```

---

## 6. 出入校 / 场馆预约（ehall qljfwapp，金智 Wisedu 非乘方组件）

> **独立系统提示**：本节接口属于**金智（Wisedu）**一站式大厅生态（`lwWiseduCgyy`、`emapflow`），**不是乘方科技教务系统的一部分**。其他高校即使使用乘方教务，也未必部署相同的大厅应用或流程 `defKey`。以参考实例体育场馆预约应用（`lwWiseduCgyy`）为例，出入校申请等流程应用结构相同。

数据接口统一格式：

```
POST https://<ehall_host>/qljfwapp/sys/lwWiseduCgyy/modules/<path>
Referer: https://<ehall_host>/qljfwapp/sys/lwWiseduCgyy/index.do
Origin: https://<ehall_host>
Accept: application/json, text/javascript, */*; q=0.01
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest
```

会话要求：3.8 的 ehall 登录 + 两个子系统会话。响应 `Content-Type` 为 `text/html` 或状态码 `401`（URL 含 `login`）即会话失效，需重新登录。

**节流**：与教务系统共用 1 秒全局队列，勿并发。

### 6.1 应用配置

```
POST .../modules/application/initSettingData.do
（空表单）
```

### 6.2 可预约场馆（开放房间）

```
POST .../modules/application/getOpeningRoom.do

BEGIN=2026-09-01&END=2026-09-08&pageSize=100&pageNumber=1
querySetting=[{"name":"HYSLX","caption":"场馆类型","linkOpt":"AND","builderList":"cbl_m_List","builder":"m_value_equal","value":"<类型代码>","value_display":"<类型代码>"}]   （可选，按类型过滤）
```

响应结构：`{ "datas": { "getOpeningRoom": { "rows": [...] } } }`，行字段含 `HYSLX`（场馆类型代码）、`HYSLX_DISPLAY`（类型名称）等（其余字段为场馆信息，以实际响应为准）。

### 6.3 场馆可用时段

```
POST .../modules/application/getSjdByRoom.do

applyDate=2026-09-01&roomId=<场馆 ID>
```

响应为时段列表（数组），每个元素为时段标识。

### 6.4 预约资格校验

```
POST .../modules/application/checkCanApply.do

YYRXM=<姓名>
YYLX=001
YYLX_DISPLAY=
YYRQ=<预约日期 YYYY-MM-DD>
SYSJ=<时段>
SYRS=1
LXDH=000
HYSLX=<类型代码>
HYSMC=<场馆名称>
BIZ_WID=<场馆 ID>
WID=<场馆 ID>
XGH=<学号>
VERIFICATION=<校验串>
```

响应 `{ "data": { "canApply": true/false, "msg": "..." } }`。预约提交前必须校验一次，`canApply=false` 时读取 `msg` 作为失败原因（典型业务文案：`来晚了一步`、`已被预约`、`不符合预约条件`、`无法预约`、`已满`、`该时段可能已被预约`）。

### 6.5 提交预约（流程发起）

```
POST https://<ehall_host>/qljfwapp/sys/emapflow/tasks/startFlow.do
Referer: https://<ehall_host>/qljfwapp/sys/lwWiseduCgyy/index.do

formData=<URL 编码后的 JSON 字符串，包含 6.4 全部字段>
id=start
sendMessage=true
commandType=start
execute=do_start
name=提交
commandEvent=com.wisedu.emap.lwWiseduCgyy.service.Impl.ApplyCheckFlowService
url=/sys/emapflow/tasks/startFlow.do
buttonType=success
taskId=
defKey=lwWiseduCgyy.MainFlow
```

响应 `{ "succeed": true/false, "error": "..." }`。

**VERIFICATION 生成算法**（提交与校验共用）：

```
raw = 学号 + YYRQ + URL编码(SYSJ) + BIZ_WID + "_WISEDU_" + 毫秒时间戳
VERIFICATION = base64(raw)
```

### 6.6 我的预约列表

```
POST .../modules/myApplication/getMyAppointmentListData.do

pageSize=10&pageNumber=1
```

### 6.7 取消预约

```
POST .../modules/myApplication/T_WISEDU_CGYY_YY_SAVE.do

WID=<预约 ID>
QXYY=<取消原因，如：用户主动取消>
QXSJ=<当前时间 YYYY-MM-DD HH:MM:SS>
SYZT=003
PAY_STATUS=CG_QX
```

---

## 7. 附录：常用字段字典

| 字段 | 含义 |
|---|---|
| `xnxqdm` | 学期代码，格式 `YYYYSS`（如 `202601` = 2026 学年第 1 学期） |
| `zc` | 学期周次（1 起） |
| `d1` / `d2` | 日历窗口起止（`YYYY-MM-DD HH:MM:SS`） |
| `kcrwdm` | 课程任务代码（选课、成绩的唯一键） |
| `kcdm` / `kcbh` / `kch` | 课程代码变体 |
| `kcmc` | 课程名称 |
| `jxbdm` | 教学班代码 |
| `cjdm` | 成绩代码（成绩分析单查询键） |
| `zcj` / `zcjfs` | 总成绩 / 分制 |
| `cjjd` | 绩点 |
| `xf` | 学分 |
| `kcflmc` / `kcdlmc` | 课程分类 / 课程类别名称 |
| `wpj` | 未评教标记（`1` = 未评教） |
| `jcdm` / `jcdm2` | 节次代码（如 `09,10`） |
| `xq` / `xqmc` | 星期几（`1`-`7`，周一至周日） |
| `qssj` / `jssj` | 开始 / 结束时间 |
| `qsrq` / `jsrq` | 开始 / 结束日期 |
| `jxcdmc` / `zdjxcdmc` | 教学场地名称 |
| `teaxms` / `teaxm` | 教师姓名 |
| `jxjhdm` | 教学计划（学习计划）代码 |
| `mbdm` | 培养方案（目标）代码 |
| `xklxdm` | 选课类型代码（如 `02`） |
| `bjdm` | 行政班内部 ID（用于班级课表查询） |
| `xsyxdm` / `zydm` | 院系代码 / 专业代码 |
| `rxnf` / `ksnd` | 入学年份 / 开设年度 |
| `szxqdm` / `xqdm` | 所在校区代码 / 校区代码（`<campus_code>`，参考值 `00001`） |
| `xdfsdm` | 修读方式代码 |
| `rwdm` | 任务代码（计划课程/重修任务键） |
| `kcptdm` / `kkbmdm` | 课程平台代码 / 开课部门代码 |
| `zxs` | 总学时 |
| `xid` | 重修已报名记录行 ID |
| `rownum_` | 服务端分页行号 |
| `shztdm` / `shztmc` / `dqshjd` | 审核状态代码 / 审核状态名称 / 当前审核节点 |
| `opration` | 前端操作列字段名（系统原始拼写如此） |
| `sfzh` | 身份证号（敏感字段，注意脱敏） |
| `jtcylxdh` | 家庭成员联系电话（敏感字段，注意脱敏） |
| `csrq` / `jtdz` | 出生日期 / 家庭地址（敏感字段，注意脱敏） |
| `bkdm` / `bkbmdm` | 补考代码 / 补考报名代码 |
| `kjbmdm` | 考级报名代码 |
| `ydrq` / `ydjzrq` / `ydsm` | 学籍异动日期 / 截止日期 / 说明 |

---

## 8. 附录：跨校适配检查清单

将本文档用于其他高校的乘方科技教务系统时，建议按以下顺序逐项抓包确认：

1. **网络与域名**
   - 确认 `<jxgl_host>` 与 `<authserver_host>`，以及校外访问是否强制经过 WebVPN / ZeroTrust 代理。
2. **统一身份认证（第 3 节）**
   - 核对 CAS 厂商、登录表单字段、密码加密方式（是否仍为 `pwdEncryptSalt` + AES-128-CBC）、图形/滑块验证码开关（`captchaSwitch`）及是否支持企业微信/短信等二次验证。
   - 确认教务回调地址是否为 `/new/ssoLogin?ticket=...`，以及移动端 `service` 是否为 `https://<jxgl_host>/app/`。
3. **学校与校区标识（第 2.1、4.2、4.8 节）**
   - 从选课入口页 `/new/student/xsxk/` 渲染的跳转链接中提取该校实际的 `<school_key>` 和 `<xklxdm>`。
   - 从班级课表页 `bjkb.page` 或 `/new/cascader/datas` 下拉框中提取该校真实的 `<campus_code>`（`xqdm` / `szxqdm`）。
4. **桌面端菜单与二开模块（第 4 节 & [docs/student-endpoints.md](docs/student-endpoints.md)）**
   - 先调用 `POST /new/desktop/getMenu` 对比菜单 URL；主干查询接口（课表、成绩、考试、学籍、培养方案）通常复用度较高，但二开模块（重修 `bcbmxx`、成绩转换 `xscjzgx`、大创/实习/问卷）及字段集可能随版本增减。
5. **移动端接口（第 5 节）**
   - 确认目标高校是否开放 `/dev-api/appapi/` 以及 `getIstoken` / `ssologin` 的参数与返回结构。
6. **业务规则与字段差异**
   - 核对绩点换算口径（`4.0` 制 vs `5.0` 制、五级制映射）与未评教字段（`wpj`）表现。
   - 核对目标高校各接口的敏感字段脱敏策略，勿假设与参考实例一致。
7. **风控与节流（第 2.4、2.6 节）**
   - 本文档的 `0.55 ~ 1.0 秒` 安全间隔、翻页 `≥ 300 ms` 间隔与 `300 秒` 冷却期均基于参考实例实测；新学校请先低频探测再确定限速策略。
8. **一站式大厅（第 6 节）**
   - 确认对方高校是否同样采用金智（Wisedu）`ehall` + `emapflow`；若不是，第 6 节整节需独立抓包重写。

---

## 许可证

MIT License。本文档为社区逆向整理成果，与乘方科技及五邑大学无关，使用风险自负。
