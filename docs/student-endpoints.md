# 学生桌面端（`/new/`）菜单与接口字段字典

> 本文档以**五邑大学（`jxgl.wyu.edu.cn`）为参考实例**，由学生账号于 `2026-12-26` 对桌面端菜单页面进行只读抓取与最小分页采样（`page=1&rows=1`）整理而成，**不含任何真实个人数据或业务值**，仅记录接口路径、推荐 `Referer` 页面、前端表格列定义与后端响应字段元信息（类型、长度范围、是否含 `*` 掩码）。跨校复用时请先核对目标学校的实际菜单与二开差异（见 [README.md §8 跨校适配检查清单](../README.md#8-附录跨校适配检查清单)）。
>
> 与主文档 [README.md](../README.md) 的分工：`README.md` 侧重认证流程、请求参数、业务规则与写操作；本文档提供学生桌面端 **41 个叶子菜单、56 个数据/关联接口**的全量索引与字段字典。机器可读版本见 [schema/student-endpoints.json](../schema/student-endpoints.json)。

## 目录

- [1. 统计概览与阅读说明](#1-统计概览与阅读说明)
- [2. 菜单 → 页面 → 数据接口覆盖表](#2-菜单--页面--数据接口覆盖表)
- [3. 接口摘要索引（56 个）](#3-接口摘要索引56-个)
- [4. 按模块接口字段字典](#4-按模块接口字段字典)
  - [4.1 信息查询](#41-信息查询)
  - [4.2 课表与校历](#42-课表与校历)
  - [4.3 报名服务](#43-报名服务)
  - [4.4 业务办理：综合与学籍](#44-业务办理综合与学籍)
  - [4.5 业务办理：实习见习](#45-业务办理实习见习)
  - [4.6 业务办理：创新项目](#46-业务办理创新项目)
  - [4.7 评价、反馈与评选](#47-评价反馈与评选)
- [5. 客户端日志与缓存脱敏提示](#5-客户端日志与缓存脱敏提示)
- [6. 已知边界与特殊接口](#6-已知边界与特殊接口)

---

## 1. 统计概览与阅读说明

| 指标 | 数值 |
|---|---|
| 学生叶子菜单总数 | `41` |
| 已关联数据接口的菜单 | `40`（唯一例外为 `选课报名` 容器页，采样时无可选批次） |
| 整理接口总数 | `56` |
| `README.md` 主文档已收录 | `17` |
| 含前端表格列定义（`columns`） | `44` |
| 默认只读采样返回非空字段 | `17` |

### 阅读说明

- **请求方法**：多数 `Datas` 只读接口在页面 JS 中使用 `POST`，但采样表明不少只读接口也接受 `GET` 并返回 `HTTP 200`；实际调用建议优先以页面抓包和 [README.md](../README.md) 中的方法为准。
- **响应容器**：
  - `rows_list`：常规 EasyUI 分页结构 `{ "rows": [...], "total": n }`
  - `root_list`：根级直接返回 JSON 数组 `[...]`（如 `getDatesOfWeek`、`getJwbKc`、`cjbgDatas`）
  - `other_dict`：非分页业务 JSON（如 `{ "code": 0/-1, "message": "...", "data": ... }`）
  - `empty_rows`：当前默认无筛选条件下返回 0 行记录，字段结构可参考前端 `columns` 列定义
- **前端隐藏列与未展示字段**：页面 HTML 中标注 `hidden: true` 或 `hiddenColumn: true` 的列仅作前端视觉隐藏，后端响应中通常仍会下发；此外部分接口后端下发了前端表格未定义列的额外字段（下文列出）。
- **关于全局隐藏列配置**：系统加载的全局表格隐藏列配置与学生侧 56 个数据接口 URL 键**无重合**，因此学生端页面上标注的隐藏列并不对应服务端裁剪。

---

## 2. 菜单 → 页面 → 数据接口覆盖表

调用具体接口时，通常需将对应的**菜单页面 URL** 或 **内嵌子页面 URL** 作为 `Referer` 请求头。

| 菜单路径 | 主页面 URL | 内嵌子页面 | 直接/内嵌数据接口 | 其他关联接口 | 备注 |
|---|---|---|---|---|---|
| 报名服务 / 报名服务 / 重修报名 | `/new/student/bcbmxx/` | — | `/new/student/bcbmxx/datas` | — | — |
| 反馈附议 | `/new/student/jxfk/fkfy.page` | — | `/new/student/jxfk/xsbjfkfyData` | — | — |
| 业务办理 / 业务办理 / 免听申请 | `/new/student/mtsq/main.page` | `/new/student/xsmtsq/xsmtsqlist.page` | `/new/student/xsmtsq/datas` | — | — |
| 业务办理 / 实习见习 / 实习结束 | `/new/student/sxjssq` | — | `/new/student/sxjssq/datas` | — | — |
| 评价信息 / 评价信息 / 结课评价 | `/new/student/teapj` | `/new/student/teapj/jkList.page`<br>`/new/student/teapj/zpList.page` | `/new/student/teapj/pjDatas`<br>`/new/student/teapj/zpPjDatas` | — | — |
| 信息查询 / 信息查询 / 缴费记录 | `/new/student/trade` | — | `/new/student/trade/tradeDatas` | — | — |
| 评价信息 / 评价信息 / 问卷调查 | `/new/student/wjdc` | — | `/new/student/wjdc/xswjdcData` | — | — |
| 信息查询 / 信息查询 / 学籍卡片 | `/new/student/xjkpxx` | `/new/student/xjkpxx/edit.page` | `/new/student/xjkpxx/datas`<br>`/new/student/xjkpxx/jtcyxxDatas` | `/new/student/xjkpxx/edit.page` | — |
| 报名服务 / 报名服务 / 竞赛报名 | `/new/student/xkjs/main.page` | `/new/student/xkjs/bmlist.page`<br>`/new/student/xkjs/cylist.page`<br>`/new/student/xkjs/main2.page` | `/new/student/xkjs/bmdatas`<br>`/new/student/xkjs/cydatas` | — | — |
| 信息查询 / 信息查询 / 教学校历 | `/new/student/xlxx/xlxxlist.page` | — | — | `/new/xlxx/data`<br>`/new/xlxx/getDatesOfWeek` | — |
| 报名服务 / 报名服务 / 补考报名 | `/new/student/xsbkbmxx/` | `/new/student/xsbkbmxx/bkbmlist.page`<br>`/new/student/xsbkbmxx/xsbkbmlist.page` | `/new/student/xsbkbmxx/datas` | `/new/student/xsbkbmxx/bmkzdatas` | — |
| 业务办理 / 业务办理 / 成绩转换 | `/new/student/xscjzgx/` | — | `/new/student/xscjzgx/cjzgxList` | — | — |
| 业务办理 /  自主实践学分 / 实践学分 | `/new/student/xscxxf/main.page` | `/new/student/xscxxf/list.page`<br>`/new/student/xscxxf/zhlist.page` | `/new/student/xscxxf/datas`<br>`/new/student/xscxxf/zhdatas` | — | — |
| 信息查询 / 信息查询 / 操作日志 | `/new/student/xsczrz` | `/new/student/xsczrz/czrzlist.page` | `/new/student/xsczrz/datas` | — | — |
| 信息查询 / 信息查询 / 课表查询 | `/new/student/xsgrkb/main.page` | `/new/student/xsgrkb/bjkb.page`<br>`/new/student/xsgrkb/jwbkb.page`<br>`/new/student/xsgrkb/qxkb.page`<br>`/new/student/xsgrkb/week.page` | `xsgrkbcx!getQxkbDataList.action`<br>`/new/student/xsgrkb/paginateQxkb` | `/new/pkrw/getJwbKc`<br>`/new/student/xsgrkb/bjZthbDatas`<br>`/new/student/xsgrkb/getBjCalendarWeekDatas`<br>`/new/student/xsgrkb/getCalendarWeekDatas`<br>`/new/student/xsgrkb/getDatesOfWeek`<br>`/new/student/xsgrkb/zthbDatas` | — |
| 业务办理 / 业务办理 / 缓考申请 | `/new/student/xshksq/xshksqlist.page` | — | `/new/student/xshksq/datas` | — | — |
| 信息查询 / 信息查询 / 学习计划 | `/new/student/xsjxjh/main.page` | — | `/new/student/xsjxjh/xsjxjhDatas`<br>`/new/student/xsjxjh/xskxjhDatas` | — | — |
| 业务办理 / 业务办理 / 结业换证 | `/new/student/xsjyhzsq/list.page` | — | `/new/student/xsjyhzsq/datas` | — | — |
| 信息查询 / 信息查询 / 课程成绩 | `/new/student/xskccj/main.page` | `/new/student/xskccj/kccjList.page`<br>`/new/student/xskccj/kccjbdList.page` | `/new/student/xskccj/kccjDatas`<br>`/new/student/xskccj/cjbgDatas` | — | — |
| 信息查询 / 信息查询 / 上课任务 | `/new/student/xskcrw/find.page` | `/new/student/xskcrw/list.page` | `/new/student/xskcrw/skrwDatas` | — | — |
| 报名服务 / 报名服务 / 考级报名 | `/new/student/xskjbm/` | — | `/new/student/xskjbm/datas` | — | — |
| 信息查询 / 信息查询 / 考级成绩 | `/new/student/xskjcj/xskjcjlist.page` | — | `/new/student/xskjcj/datas` | — | — |
| 信息查询 / 信息查询 / 考勤明细 | `/new/student/xskqmx/list.page` | — | `/new/student/xskqmx/kqmxData` | — | — |
| 信息查询 / 信息查询 / 考试安排 | `/new/student/xsksrw/list.page` | — | `/new/student/xsksrw/paginateXsksrw` | — | — |
| 业务办理 / 创新项目 / 变更申请 | `/new/student/xsktbgsq/list.page` | — | `/new/student/xsktbgsq/datas` | — | — |
| 业务办理 / 创新项目 / 报销申请 | `/new/student/xsktbxsq/list.page` | — | `/new/student/xsktbxsq/datas` | — | — |
| 业务办理 / 创新项目 / 成果申报 | `/new/student/xsktcgsb/list.page` | — | `/new/student/xsktcgsb/datas` | — | — |
| 业务办理 / 创新项目 / 结题申请 | `/new/student/xsktjtsq/list.page` | — | `/new/student/xsktjtsq/datas` | — | — |
| 业务办理 / 创新项目 / 大创申报 | `/new/student/xsktsb/main.page` | `/new/student/xsktsb/cyktlist.page`<br>`/new/student/xsktsb/ktzkfind.page`<br>`/new/student/xsktsb/ktzklist.page` | `/new/student/xsktsb/cyktdatas`<br>`/new/student/xsktsb/ktzkdatas` | — | — |
| 业务办理 / 业务办理 / 免修申请 | `/new/student/xsmxsq/xsmxsqlist.page` | — | `/new/student/xsmxsq/datas` | — | — |
| 业务办理 / 业务办理 / 请假申请 | `/new/student/xsqjsq` | — | `/new/student/xsqjsq/datas` | — | — |
| 信息查询 / 信息查询 / 试题练习 | `/new/student/xssjlx/list.page` | `/new/student/xssjlx/sjlxfind.page`<br>`/new/student/xssjlx/sjlxlist.page` | `/new/student/xssjlx/lxdatas` | — | — |
| 业务办理 / 实习见习 / 实习任务 | `/new/student/xssxap` | — | `/new/student/xssxap/xssxapData` | — | — |
| 信息查询 / 信息查询 / 体测成绩 | `/new/student/xstccj` | — | `/new/student/xstccj/datas` | — | — |
| 报名服务 / 报名服务 / 选退申请 | `/new/student/xstkxx/` | — | `/new/student/xstkxx/datas` | — | — |
| 业务办理 / 学籍变动 / 学籍变动 | `/new/student/xsxjydsq/` | — | `/new/student/xsxjydsq/datas` | — | — |
| 报名服务 / 报名服务 / 选课报名 | `/new/student/xsxk/` | — | — | — | 选课批次容器页：服务端本次渲染未给出任何可选批次链接（当前无可选选课批次） |
| 信息查询 / 信息查询 / 学期注册 | `/new/student/xsxqzccx/list.page` | — | `/new/student/xsxqzccx/datas` | — | — |
| 信息查询 / 信息查询 / 学籍预警 | `/new/student/xsyjjcsq/list.page` | — | `/new/student/xsyjjcsq/datas` | — | — |
| 教师评选 | `/new/student/xsyxteapx` | — | — | `/new/student/xsyxteapx/listTeaxx` | — |
| 业务办理 / 实习见习 / 自主联系 | `/new/student/xszzlx/list.page` | — | `/new/student/xszzlx/datas` | — | — |

---

## 3. 接口摘要索引（56 个）

| 数据接口路径 | 所属模块 | 主文档已录 | 方法/HTTP | 容器 | 前端列数 | 采样字段数 | 未入列字段数 | 备注 |
|---|---|---|---|---|---:|---:|---:|---|
| `/new/pkrw/getJwbKc` | 课表查询 | 否 | `GET` / `200` | `root_list` | 0 | 2 | 0 | — |
| `/new/student/bcbmxx/datas` | 重修报名 | 是 | `POST` / `200` | — | 17 | 28 | 13 | — |
| `/new/student/jxfk/xsbjfkfyData` | 反馈附议 | 否 | `POST` / `200` | — | 10 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/sxjssq/datas` | 实习结束 | 否 | `POST` / `200` | — | 10 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/teapj/pjDatas` | 结课评价 | 是 | `POST` / `200` | `empty_rows` | 6 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/teapj/zpPjDatas` | 结课评价 | 否 | `POST` / `200` | `empty_rows` | 6 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/trade/tradeDatas` | 缴费记录 | 否 | `POST` / `200` | — | 15 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/wjdc/xswjdcData` | 问卷调查 | 否 | `GET` / `200` | `empty_rows` | 8 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xjkpxx/datas` | 学籍卡片 | 否 | `GET` / `200` | `empty_rows` | 6 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xjkpxx/edit.page` | 学籍卡片 | 是 | `GET` / `200` | — | 0 | — | 0 | HTTP 200 非 JSON 响应 |
| `/new/student/xjkpxx/jtcyxxDatas` | 学籍卡片 | 是 | `GET` / `200` | `rows_list` | 7 | 8 | 1 | — |
| `/new/student/xkjs/bmdatas` | 竞赛报名 | 否 | `GET` / `200` | `empty_rows` | 21 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xkjs/cydatas` | 竞赛报名 | 否 | `GET` / `200` | `empty_rows` | 25 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsbkbmxx/bmkzdatas` | 补考报名 | 否 | `GET` / `200` (code=0) | — | 0 | — | 0 | 返回非分页业务 JSON（如权限/参数 code 提示） |
| `/new/student/xsbkbmxx/datas` | 补考报名 | 否 | `GET` / `200` | `rows_list` | 18 | 36 | 19 | — |
| `/new/student/xscjzgx/cjzgxList` | 成绩转换 | 否 | `GET` / `200` | `empty_rows` | 20 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xscxxf/datas` | 实践学分 | 是 | `GET` / `200` | `rows_list` | 23 | 29 | 8 | — |
| `/new/student/xscxxf/zhdatas` | 实践学分 | 否 | `GET` / `200` | `empty_rows` | 12 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsczrz/datas` | 操作日志 | 否 | `GET` / `0` | — | 4 | — | 0 | 读取超时或传输异常，为保护数据库未重试；字段参考前端列定义 |
| `/new/student/xsgrkb/bjZthbDatas` | 课表查询 | 否 | `GET` / `200` | `other_dict` | 0 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsgrkb/getBjCalendarWeekDatas` | 课表查询 | 是 | `GET` / `200` (code=-1) | — | 0 | — | 0 | 返回非分页业务 JSON（如权限/参数 code 提示） |
| `/new/student/xsgrkb/getCalendarWeekDatas` | 课表查询 | 是 | `GET` / `200` (code=-1) | — | 0 | — | 0 | 返回非分页业务 JSON（如权限/参数 code 提示） |
| `/new/student/xsgrkb/getDatesOfWeek` | 课表查询 | 否 | `GET` / `200` | `root_list` | 0 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsgrkb/paginateQxkb` | 课表查询 | 是 | `GET` / `200` | `other_dict` | 0 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsgrkb/zthbDatas` | 课表查询 | 否 | `GET` / `200` | `rows_list` | 0 | 16 | 0 | — |
| `/new/student/xshksq/datas` | 缓考申请 | 否 | `GET` / `200` | `empty_rows` | 16 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsjxjh/xsjxjhDatas` | 学习计划 | 是 | `GET` / `200` | `rows_list` | 11 | 15 | 6 | — |
| `/new/student/xsjxjh/xskxjhDatas` | 学习计划 | 否 | `GET` / `200` | `empty_rows` | 11 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsjyhzsq/datas` | 结业换证 | 否 | `GET` / `200` | `empty_rows` | 7 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xskccj/cjbgDatas` | 课程成绩 | 否 | `GET` / `200` | `root_list` | 14 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xskccj/kccjDatas` | 课程成绩 | 是 | `GET` / `200` | `rows_list` | 21 | 40 | 22 | — |
| `/new/student/xskcrw/skrwDatas` | 上课任务 | 是 | `GET` / `200` | `rows_list` | 21 | 31 | 13 | — |
| `/new/student/xskjbm/datas` | 考级报名 | 否 | `GET` / `200` | `rows_list` | 10 | 19 | 10 | — |
| `/new/student/xskjcj/datas` | 考级成绩 | 是 | `GET` / `200` | `rows_list` | 13 | 22 | 9 | — |
| `/new/student/xskqmx/kqmxData` | 考勤明细 | 否 | `GET` / `200` | `empty_rows` | 11 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsksrw/paginateXsksrw` | 考试安排 | 是 | `GET` / `200` | `rows_list` | 21 | 28 | 8 | — |
| `/new/student/xsktbgsq/datas` | 变更申请 | 否 | `GET` / `200` | `empty_rows` | 10 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsktbxsq/datas` | 报销申请 | 否 | `GET` / `200` | `empty_rows` | 12 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsktcgsb/datas` | 成果申报 | 否 | `GET` / `200` | `empty_rows` | 11 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsktjtsq/datas` | 结题申请 | 否 | `GET` / `200` | `empty_rows` | 12 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsktsb/cyktdatas` | 大创申报 | 否 | `GET` / `200` | `empty_rows` | 40 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsktsb/ktzkdatas` | 大创申报 | 否 | `GET` / `200` | `empty_rows` | 26 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsmtsq/datas` | 免听申请 | 否 | `GET` / `200` | `rows_list` | 15 | 20 | 7 | — |
| `/new/student/xsmxsq/datas` | 免修申请 | 否 | `GET` / `200` | `empty_rows` | 19 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsqjsq/datas` | 请假申请 | 是 | `GET` / `200` | `rows_list` | 19 | 34 | 16 | — |
| `/new/student/xssjlx/lxdatas` | 试题练习 | 否 | `GET` / `200` | `empty_rows` | 8 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xssxap/xssxapData` | 实习任务 | 否 | `GET` / `200` | `empty_rows` | 19 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xstccj/datas` | 体测成绩 | 是 | `GET` / `200` | `rows_list` | 38 | 50 | 13 | — |
| `/new/student/xstkxx/datas` | 选退申请 | 否 | `GET` / `200` | `empty_rows` | 19 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsxjydsq/datas` | 学籍变动 | 否 | `GET` / `200` | `rows_list` | 11 | 32 | 22 | — |
| `/new/student/xsxqzccx/datas` | 学期注册 | 否 | `GET` / `200` | `rows_list` | 3 | 5 | 2 | — |
| `/new/student/xsyjjcsq/datas` | 学籍预警 | 是 | `GET` / `200` | `empty_rows` | 10 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/student/xsyxteapx/listTeaxx` | 教师评选 | 否 | `GET` / `500` | — | 0 | — | 0 | HTML 片段搜索接口（非 JSON 表格，返回教师卡片片段，前端 doSearch 需选定学期） |
| `/new/student/xszzlx/datas` | 自主联系 | 否 | `GET` / `200` | `empty_rows` | 30 | 0 | 0 | 默认条件 0 行，见前端列 |
| `/new/xlxx/data` | 教学校历 | 否 | `POST` / `200` (code=0) | `rows_list` | 0 | 0 | 0 | — |
| `/new/xlxx/getDatesOfWeek` | 教学校历 | 是 | `GET` / `200` | `root_list` | 0 | 0 | 0 | 默认条件 0 行，见前端列 |

---

## 4. 按模块接口字段字典

### 4.1 信息查询

#### `/new/student/trade/tradeDatas` — 缴费记录

- 推荐 `Referer` / 来源页：`/new/student/trade`
- 采样：`POST` → HTTP `200`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `trade_no` | — | 否 |
| `tradeno` | 交易号 | 否 |
| `body` | 课程名称 | 否 |
| `jfje` | 缴费金额 | 否 |
| `order_id` | 支付订单号 | 否 |
| `pay_status` | 支付状态 | 否 |
| `pay_times` | 支付时间 | 否 |
| `cjr` | 创建人 | 否 |
| `cjsj` | 创建时间 | 否 |
| `sqsj` | 退款申请时间 | 否 |
| `sqyy` | 退款原因 | 否 |
| `shztdm` | 审核状态 | 否 |
| `tkcl` | 退款状态 | 否 |
| `clr` | 处理人 | 否 |
| `opration` | 退费申请 | 否 |

#### `/new/student/xjkpxx/datas` — 学籍卡片

- 推荐 `Referer` / 来源页：`/new/student/xjkpxx/edit.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `grjldm` | — | 是 |
| `qssj` | 起始时间 | 否 |
| `jssj` | 结束时间 | 否 |
| `zw` | 职务 | 否 |
| `zmr` | 证明人 | 否 |
| `szxx` | 所在学校 | 否 |

#### `/new/student/xjkpxx/edit.page` — 学籍卡片

- 推荐 `Referer` / 来源页：`/new/student/xjkpxx`
- 采样：`GET` → HTTP `200`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：HTTP 200 非 JSON 响应

表单字段名（共 `48` 个，`input`/`select` 的 `name` 属性）：

`byzsyjdz`, `csrq`, `ctxPath`, `cym`, `dabh`, `dazjbz`, `dazjdwdz`, `dazjdwlxdh`, `dazjdwmc`, `dh`, `dorm`, `email`, `hjlb`, `icq`, `ismarried`, `istysb`, `jfdm`, `jfyy`, `jg`, `jgsf`, `jgsq`, `jsr`, `jtdz`, `khh`, `ksh`, `lysf`, `lyzx`, `mmtip`, `mzdm`, `py`, `renderer`, `rxrq`, `schoolKey`, `sfblda`, `sfyqyjda`, `sfzh`, `sjdz`, `syd`, `wldh`, `wxzh`, `xbdm`, `xsbrlxfs`, `xsywxm`, `xxisdyzy`, `xymzdm`, `yhzh`, `zjlxdm`, `zzmmdm`

#### `/new/student/xjkpxx/jtcyxxDatas` — 学籍卡片

- 推荐 `Referer` / 来源页：`/new/student/xjkpxx/edit.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=2`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `jtcydm` | — | 前端列（隐藏） | str，len=8 | — |
| `jtcyxm` | 姓名 | 前端列 | str，len=2..3 | — |
| `jtcygx` | 与本人关系 | 前端列 | str，len=2 | — |
| `jtcygzdw` | 工作单位 | 前端列 | str，len=13 | — |
| `jtcyrhzw` | 任何职务 | 前端列 | str，len=0 | — |
| `jtcylxdh` | 联系电话 | 前端列 | str，len=11 | 敏感命名字段，采样未打码 |
| `bz` | 备注 | 前端列 | str，len=0 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |

#### `/new/student/xsczrz/datas` — 操作日志

- 推荐 `Referer` / 来源页：`/new/student/xsczrz/czrzlist.page`
- 采样：`GET` → HTTP `0`
- 说明：读取超时或传输异常，为保护数据库未重试；字段参考前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `menumc` | 名称 | 否 |
| `rzdes` | 描述 | 否 |
| `ip` | IP地址 | 否 |
| `times` | 操作时间 | 否 |

#### `/new/student/xsjxjh/xsjxjhDatas` — 学习计划

- 推荐 `Referer` / 来源页：`/new/student/xsjxjh/main.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=5`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `jxjhdm` | — | 前端列 | str，len=7 | — |
| `sfbmsh` | — | 前端列（隐藏） | str，len=1 | — |
| `shztdm` | — | 前端列（隐藏） | str，len=0..1 | — |
| `jxjhbh` | 计划编号 | 前端列 | str，len=8..10 | — |
| `nd` | 年级 | 前端列 | int，len=4 | — |
| `sydx` | 适用对象 | 前端列 | str，len=10..15 | — |
| `jhlxmc` | 计划类型 | 前端列 | str，len=4 | — |
| `wbsm1` | 培养方案 | 前端列 | — | 采样未返回 |
| `jhfxmc` | 模块方向 | 前端列 | str，len=0 | — |
| `bz` | 备注 | 前端列 | str，len=0 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `islocked` | — | 仅后端响应 | str，len=0..1 | — |
| `jhfxdm` | — | 仅后端响应 | str，len=0 | — |
| `jhlxdm` | — | 仅后端响应 | str，len=2 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sfsc` | — | 仅后端响应 | str，len=1 | — |
| `syzydm` | — | 仅后端响应 | str，len=0..9 | — |

#### `/new/student/xsjxjh/xskxjhDatas` — 学习计划

- 推荐 `Referer` / 来源页：`/new/student/xsjxjh/main.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `jxjhdm` | — | 否 |
| `jxjhbh` | 计划编号 | 否 |
| `nd` | 计划年度 | 否 |
| `sydx` | 适用对象 | 否 |
| `jhlxmc` | 计划类型 | 否 |
| `wbsm1` | 培养方案 | 否 |
| `kcs` | 课程数 | 否 |
| `maxrs` | 限报人数 | 否 |
| `bmrs` | 报名人数 | 否 |
| `bz` | 备注 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xskccj/cjbgDatas` — 课程成绩

- 推荐 `Referer` / 来源页：`/new/student/xskccj/kccjbdList.page`
- 采样：`GET` → HTTP `200`，容器 `root_list`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `cjbgdm` | — | 否 |
| `xnxqmc` | 学年学期 | 否 |
| `kcbh` | 课程编号 | 否 |
| `kcmc` | 课程名称 | 否 |
| `kcdlmc` | 课程大类 | 否 |
| `xdfsmc` | 修读方式 | 否 |
| `ksxzmc` | 考试性质 | 否 |
| `cjfsmc` | 成绩方式 | 否 |
| `cjbzmc` | 成绩标志 | 否 |
| `bgqzcj` | 变更前 | 否 |
| `bghzcj` | 变更后 | 否 |
| `lastshr` | 审核结果 | 否 |
| `shztmc` | 审核状态 | 否 |
| `detail` | 操作 | 否 |

#### `/new/student/xskccj/kccjDatas` — 课程成绩

- 推荐 `Referer` / 来源页：`/new/student/xskccj/kccjList.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=62`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `xnxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `kcbh` | 课程编号 | 前端列 | str，len=7..10 | — |
| `kcmc` | 课程名称 | 前端列 | str，len=6..9 | — |
| `kkbmmc` | 开课学院 | 前端列 | str，len=6..9 | — |
| `zcj` | 总成绩 | 前端列 | str，len=1..2 | — |
| `cjjd` | 绩点 | 前端列 | float/int，len=1..3 | — |
| `zxs` | 学时 | 前端列 | int，len=2 | — |
| `xf` | 学分 | 前端列 | int，len=1 | — |
| `kcdlmc` | 课程大类 | 前端列 | str，len=3..7 | — |
| `kcflmc` | 课程分类 | 前端列 | str，len=0 | — |
| `xdfsmc` | 修读方式 | 前端列 | str，len=2 | — |
| `ksxzdm` | — | 前端列（隐藏） | str，len=1 | — |
| `ksxzmc` | 考试性质 | 前端列 | str，len=4 | — |
| `cjfsmc` | 成绩方式 | 前端列 | str，len=3 | — |
| `rwdm` | 任务编号 | 前端列 | str，len=7 | — |
| `isactive` | 有效 | 前端列 | str，len=1 | — |
| `ismax` | 最大成绩 | 前端列 | str，len=1 | — |
| `cjbzmc` | 成绩标志 | 前端列 | str，len=0..2 | — |
| `tagmc` | 课程标签 | 前端列 | — | 采样未返回 |
| `tips` | 提示 | 前端列 | — | 采样未返回 |
| `detail` | 操作 | 前端列 | — | 采样未返回 |
| `bz` | — | 仅后端响应 | str，len=0 | — |
| `cjdm` | — | 仅后端响应 | str，len=8 | — |
| `isxsjd` | — | 仅后端响应 | str，len=1 | — |
| `kcdm` | — | 仅后端响应 | str，len=7..9 | — |
| `kcptbh` | — | 仅后端响应 | str，len=1 | — |
| `kcrwdm` | — | 仅后端响应 | str，len=7 | — |
| `kcywmc` | — | 仅后端响应 | str，len=23..51 | — |
| `khfsdm` | — | 仅后端响应 | str，len=2 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `wpj` | — | 仅后端响应 | str，len=1 | — |
| `wpjbz` | — | 仅后端响应 | str，len=0 | — |
| `wzc` | — | 仅后端响应 | str，len=1 | — |
| `wzcbz` | — | 仅后端响应 | str，len=0 | — |
| `xdfsdm` | — | 仅后端响应 | str，len=2 | — |
| `xmmc` | — | 仅后端响应 | str，len=0 | — |
| `xnxqdm` | — | 仅后端响应 | str，len=6 | — |
| `xsbh` | — | 仅后端响应 | str，len=10 | — |
| `xsckcj` | — | 仅后端响应 | str，len=1 | — |
| `xsckcjbz` | — | 仅后端响应 | str，len=0 | — |
| `xsdm` | — | 仅后端响应 | str，len=9 | — |
| `xsxm` | — | 仅后端响应 | str，len=3 | — |
| `zcjfs` | — | 仅后端响应 | int，len=1..2 | — |

#### `/new/student/xskcrw/skrwDatas` — 上课任务

- 推荐 `Referer` / 来源页：`/new/student/xskcrw/list.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=81`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `kcbh` | 课程编号 | 前端列 | str，len=7..10 | — |
| `kcmc` | 课程名称 | 前端列 | str，len=4..10 | — |
| `kcbq` | 课程标签 | 前端列 | str，len=2..3 | — |
| `jxbmc` | 教班名称 | 前端列 | str，len=5..27 | — |
| `jxbrs` | 人数 | 前端列 | int，len=2..3 | — |
| `teaxm` | 课程负责人 | 前端列 | str，len=3..12 | — |
| `jhlxmc` | 计划类型 | 前端列 | str，len=4..7 | — |
| `jhxs` | 学时 | 前端列 | int，len=1..2 | — |
| `xf` | 学分 | 前端列 | int，len=1 | — |
| `xdfsmc` | 修读方式 | 前端列 | str，len=2 | — |
| `kcdlmc` | 课程大类 | 前端列 | str，len=3..8 | — |
| `khfsmc` | 考核方式 | 前端列 | str，len=2 | — |
| `kcflmc` | 课程分类 | 前端列 | str，len=0..9 | — |
| `xzfsmc` | 选中方式 | 前端列 | str，len=2..3 | — |
| `kcrwdm` | 开课编号 | 前端列 | str，len=7 | — |
| `xxpt` | 学习平台 | 前端列 | str，len=0 | — |
| `ismt` | 课程免听 | 前端列 | str，len=1 | — |
| `opration` | 教学周历 | 前端列 | — | 采样未返回 |
| `bz` | 备注 | 前端列 | str，len=0 | — |
| `kcfz` | 分组安排 | 前端列 | — | 采样未返回 |
| `comment` | 留言板 | 前端列 | — | 采样未返回 |
| `cjr` | — | 仅后端响应 | str，len=3 | — |
| `cjsj` | — | 仅后端响应 | str，len=19 | — |
| `jcnum` | — | 仅后端响应 | int，len=1 | — |
| `jxbdm` | — | 仅后端响应 | str，len=7 | — |
| `kkxf` | — | 仅后端响应 | int，len=1 | — |
| `kkxs` | — | 仅后端响应 | int，len=1..2 | — |
| `lcjteadm` | — | 仅后端响应 | str，len=9 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `rwdm` | — | 仅后端响应 | str，len=7 | — |
| `skjsdms` | — | 仅后端响应 | str，len=0..9 | — |
| `xid` | — | 仅后端响应 | str，len=7 | — |
| `xmmc` | — | 仅后端响应 | str，len=0 | — |
| `yfz` | — | 仅后端响应 | str，len=0..1 | — |

#### `/new/student/xskjcj/datas` — 考级成绩

- 推荐 `Referer` / 来源页：`/new/student/xskjcj/xskjcjlist.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=3`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `kjcjdm` | — | 前端列 | str，len=9 | — |
| `xnxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `kjkcmc` | 考级课程 | 前端列 | str，len=4..8 | — |
| `kssj` | 考试时间 | 前端列 | str，len=10 | — |
| `zcj` | 总成绩 | 前端列 | int，len=3 | — |
| `zkzh` | 准考证号 | 前端列 | str，len=0..15 | — |
| `cjbzmc` | 成绩标志 | 前端列 | str，len=0 | — |
| `xm1cj` | 听力成绩 | 前端列 | str/int，len=0..3 | — |
| `xm2cj` | 阅读成绩 | 前端列 | str/int，len=0..3 | — |
| `xm3cj` | 写作成绩 | 前端列 | str/int，len=0..2 | — |
| `xm4cj` | 综合成绩 | 前端列 | str，len=0 | — |
| `xm5cj` | 口语成绩 | 前端列 | str，len=0..2 | — |
| `bz` | 备注 | 前端列 | str，len=0..17 | — |
| `bjmc` | — | 仅后端响应 | str，len=6 | — |
| `djmc` | — | 仅后端响应 | str，len=0 | — |
| `kjkcbh` | — | 仅后端响应 | str，len=3 | — |
| `pyccmc` | — | 仅后端响应 | str，len=2 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sfzh` | — | 仅后端响应 | str，len=66 | 敏感命名字段，采样未打码 |
| `xsyxmc` | — | 仅后端响应 | str，len=9 | — |
| `xz` | — | 仅后端响应 | int，len=1 | — |
| `zymc` | — | 仅后端响应 | str，len=13 | — |

#### `/new/student/xskqmx/kqmxData` — 考勤明细

- 推荐 `Referer` / 来源页：`/new/student/xskqmx/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `key` | — | 否 |
| `kcrwdm` | 开课编号 | 否 |
| `kcmc` | 课程 | 否 |
| `jxbmc` | 教学班名称 | 否 |
| `teaxms` | 授课教师 | 否 |
| `qsrq` | 日期 | 否 |
| `zc` | 周次 | 否 |
| `xq` | 星期 | 否 |
| `jcdm` | 节次 | 否 |
| `kqlxmc` | 考勤情况 | 否 |
| `cjsj` | 申请时间 | 否 |

#### `/new/student/xsksrw/paginateXsksrw` — 考试安排

- 推荐 `Referer` / 来源页：`/new/student/xsksrw/list.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=39`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `ksrcdm` | — | 前端列 | str，len=9 | — |
| `xsbh` | 学号 | 前端列 | str，len=10 | — |
| `xsxm` | 姓名 | 前端列 | str，len=3 | — |
| `kcmc` | 考试课程 | 前端列 | str，len=4..20 | — |
| `xs` | 学时 | 前端列 | int，len=2 | — |
| `sjbh` | 试卷编号 | 前端列 | str，len=9..15 | — |
| `ksxsmc` | 考试形式 | 前端列 | str，len=2 | — |
| `khxsmc` | 考核形式 | 前端列 | str，len=2..3 | — |
| `ksrq` | 考试日期 | 前端列 | str，len=10 | — |
| `kssj` | 考试时间 | 前端列 | str，len=18 | — |
| `zc` | 考试周次 | 前端列 | str，len=2 | — |
| `xq` | 考试星期 | 前端列 | str，len=1 | — |
| `jcdm2` | 占用节次 | 前端列 | str，len=5 | — |
| `xqmc` | 考试校区 | 前端列 | str，len=4 | — |
| `kscdmc` | 考试场地 | 前端列 | str，len=6..29 | — |
| `zwh` | 座位号 | 前端列 | str，len=0 | — |
| `sfhk` | 缓考 | 前端列 | str，len=0 | — |
| `ksaplxmc` | 安排类型 | 前端列 | str，len=3..6 | — |
| `kslbmc` | 考试类别 | 前端列 | str，len=4 | — |
| `bz` | 备注 | 前端列 | str，len=0..31 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `dtkssj` | — | 仅后端响应 | str，len=0 | — |
| `jjzt` | — | 仅后端响应 | str，len=1 | — |
| `jkteaxms` | — | 仅后端响应 | str，len=0 | — |
| `kcbh` | — | 仅后端响应 | str，len=7..10 | — |
| `ksfs` | — | 仅后端响应 | str，len=0 | — |
| `ksxs` | — | 仅后端响应 | str，len=1 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `xnxqdm` | — | 仅后端响应 | str，len=6 | — |

#### `/new/student/xssjlx/lxdatas` — 试题练习

- 推荐 `Referer` / 来源页：`/new/student/xssjlx/sjlxlist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `lxdm` | — | 否 |
| `lxsj` | 练习时间 | 否 |
| `ztcmc` | 练习题库 | 否 |
| `zts` | 总题数 | 否 |
| `zqs` | 正确题数 | 否 |
| `cws` | 错误题数 | 否 |
| `wds` | 未答题数 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xstccj/datas` — 体测成绩

- 推荐 `Referer` / 来源页：`/new/student/xstccj`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=3`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `xnxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `sg` | 身高 | 前端列 | str，len=5 | — |
| `tz` | 体重 | 前端列 | str，len=4 | — |
| `tzpf` | 体重评分 | 前端列 | str，len=3 | — |
| `tzdj` | 体重等级 | 前端列 | str，len=2 | — |
| `fhl` | 肺活量 | 前端列 | str，len=6 | — |
| `fhlpf` | 肺活量评分 | 前端列 | str，len=2..3 | — |
| `fhldj` | 肺活量等级 | 前端列 | str，len=2 | — |
| `wsm` | 50米跑 | 前端列 | str，len=3 | — |
| `wsmpf` | 50米跑评分 | 前端列 | str，len=2 | — |
| `wsmdj` | 50米跑等级 | 前端列 | str，len=2 | — |
| `yqmorbbm` | 1000/800米跑 | 前端列 | str，len=3 | — |
| `yqmorbbmpf` | 1000/800米跑评分 | 前端列 | str，len=2 | — |
| `yqmorbbmdj` | 1000/800米跑等级 | 前端列 | str，len=2 | — |
| `yqmorbbmjf` | 1000/800米跑加分 | 前端列 | str，len=0 | — |
| `zwtqq` | 坐位体前屈 | 前端列 | str，len=3..4 | — |
| `zwtqqpf` | 坐位体前屈评分 | 前端列 | str，len=2 | — |
| `zwtqqdj` | 坐位体前屈等级 | 前端列 | str，len=2 | — |
| `ldty` | 立定跳远 | 前端列 | str，len=5 | — |
| `ldtypf` | 立定跳远评分 | 前端列 | str，len=2 | — |
| `ldtydj` | 立定跳远等级 | 前端列 | str，len=2..3 | — |
| `ytxsorywqz` | 引体向上/仰卧起坐 | 前端列 | str，len=4 | — |
| `ytxsorywqzpf` | 引体向上/仰卧起坐评分 | 前端列 | str，len=3 | — |
| `ytxsorywqzdj` | 引体向上/仰卧起坐等级 | 前端列 | str，len=2 | — |
| `ytxsorywqzjf` | 引体向上/仰卧起坐加分 | 前端列 | str，len=0 | — |
| `zylysl` | 左眼裸眼视力 | 前端列 | str，len=0 | — |
| `yylysl` | 右眼裸眼视力 | 前端列 | str，len=0 | — |
| `zyqgbz` | 左眼屈光不正 | 前端列 | str，len=0 | — |
| `yyqgbz` | 右眼屈光不正 | 前端列 | str，len=0 | — |
| `zycj` | 左眼串镜 | 前端列 | str，len=0 | — |
| `yycj` | 右眼串镜 | 前端列 | str，len=0 | — |
| `fjf` | 附加分 | 前端列 | str，len=0 | — |
| `zf` | 标准总分 | 前端列 | str，len=4 | — |
| `dj` | 等级 | 前端列 | str，len=2 | — |
| `cjbzmc` | 成绩标志 | 前端列 | str，len=1 | — |
| `tips` | 提示 | 前端列 | — | 采样未返回 |
| `teaxm` | 测试教师 | 前端列 | str，len=0 | — |
| `dh` | 电话 | 前端列 | str，len=0 | — |
| `bjbh` | — | 仅后端响应 | str，len=6 | — |
| `bjmc` | — | 仅后端响应 | str，len=6 | — |
| `csrq` | — | 仅后端响应 | str，len=8 | 敏感命名字段，采样未打码 |
| `iscx` | — | 仅后端响应 | str，len=1 | — |
| `jtdz` | — | 仅后端响应 | str，len=13 | 敏感命名字段，采样未打码 |
| `mzmc` | — | 仅后端响应 | str，len=2 | — |
| `njbh` | — | 仅后端响应 | str，len=2 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sfzh` | — | 仅后端响应 | str，len=4，含`*`掩码 | 响应带 `*` 掩码 |
| `xbdm` | — | 仅后端响应 | str，len=1 | — |
| `xsbh` | — | 仅后端响应 | str，len=10 | — |
| `xsly` | — | 仅后端响应 | str，len=6，含`*`掩码 | 响应带 `*` 掩码 |
| `xsxm` | — | 仅后端响应 | str，len=3 | — |

#### `/new/student/xsxqzccx/datas` — 学期注册

- 推荐 `Referer` / 来源页：`/new/student/xsxqzccx/list.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=5`

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `xnxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `zczt` | 注册状态 | 前端列 | str，len=3 | — |
| `xssqzczt` | 申请状态 | 前端列 | str，len=1 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `xsdm` | — | 仅后端响应 | str，len=9 | — |

#### `/new/student/xsyjjcsq/datas` — 学籍预警

- 推荐 `Referer` / 来源页：`/new/student/xsyjjcsq/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `yjdm` | — | 否 |
| `xnxqmc` | 学年学期 | 否 |
| `xsbh` | 学号 | 否 |
| `xsxm` | 姓名 | 否 |
| `bjmc` | 班级 | 否 |
| `yjlxmc` | 预警类型 | 否 |
| `yjxx` | 预警信息 | 否 |
| `shztmc` | 审核状态 | 否 |
| `qrzt` | 确认状态 | 否 |
| `opration` | 操作 | 否 |

### 4.2 课表与校历

#### `/new/pkrw/getJwbKc` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/jwbkb.page`
- 采样：`GET` → HTTP `200`，容器 `root_list`

| 字段名 | 采样类型/长度 | 说明 |
|---|---|---|
| `kcdm` | str，len=7 | — |
| `kcmc` | str，len=4..10 | — |

#### `/new/student/xsgrkb/bjZthbDatas` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/bjkb.page`
- 采样：`GET` → HTTP `200`，容器 `other_dict`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

#### `/new/student/xsgrkb/getBjCalendarWeekDatas` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/bjkb.page`
- 采样：`GET` → HTTP `200`，业务 `code=-1`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：返回非分页业务 JSON（如权限/参数 code 提示）

#### `/new/student/xsgrkb/getCalendarWeekDatas` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/week.page`
- 采样：`GET` → HTTP `200`，业务 `code=-1`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：返回非分页业务 JSON（如权限/参数 code 提示）

#### `/new/student/xsgrkb/getDatesOfWeek` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/week.page`
- 采样：`GET` → HTTP `200`，容器 `root_list`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

#### `/new/student/xsgrkb/paginateQxkb` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/qxkb.page`
- 采样：`GET` → HTTP `200`，容器 `other_dict`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

#### `/new/student/xsgrkb/zthbDatas` — 课表查询

- 推荐 `Referer` / 来源页：`/new/student/xsgrkb/week.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`

| 字段名 | 采样类型/长度 | 说明 |
|---|---|---|
| `bapjxcd` | str，len=1 | — |
| `flfzmc` | str，len=0 | — |
| `jsrq` | str，len=2 | — |
| `jxbmc` | str，len=6 | — |
| `jxbrs` | int，len=2 | — |
| `jxcdmc` | str，len=0 | — |
| `jxhjmc` | str，len=2 | — |
| `kcmc` | str，len=4 | — |
| `kcrwdm` | str，len=7 | — |
| `kxh` | int，len=1 | — |
| `pkrs` | int，len=2 | — |
| `qsrq` | str，len=2 | — |
| `sknrjj` | str，len=0 | — |
| `teaxms` | str，len=3 | — |
| `xnxqmc` | str，len=11 | — |
| `xslxmc` | str，len=1 | — |

#### `/new/xlxx/data` — 教学校历

- 推荐 `Referer` / 来源页：`/new/student/xlxx/xlxxlist.page`
- 采样：`POST` → HTTP `200`，业务 `code=0`，容器 `rows_list`

#### `/new/xlxx/getDatesOfWeek` — 教学校历

- 推荐 `Referer` / 来源页：`/new/student/xlxx/xlxxlist.page`
- 采样：`GET` → HTTP `200`，容器 `root_list`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

### 4.3 报名服务

#### `/new/student/bcbmxx/datas` — 重修报名

- 推荐 `Referer` / 来源页：`/new/student/bcbmxx/`
- 采样：`POST` → HTTP `200`，采样 `total=2`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `xid` | — | 前端列 | str，len=7 | — |
| `zt` | 开课状态 | 前端列 | str，len=1 | — |
| `xsbh` | 学号 | 前端列 | str，len=10 | — |
| `xsxm` | 姓名 | 前端列 | str，len=3 | — |
| `kcmc` | 课程名称 | 前端列 | str，len=6..7 | — |
| `jxbmc` | 教学班 | 前端列 | str，len=6..20 | — |
| `zxs` | 总学时 | 前端列 | int，len=2 | — |
| `xf` | 学分 | 前端列 | int，len=1 | — |
| `xdfsmc` | 修读方式 | 前端列 | str，len=2 | — |
| `kcdlmc` | 课程大类 | 前端列 | str，len=5..6 | — |
| `ksxzmc` | 考试性质 | 前端列 | str，len=2 | — |
| `xzfsmc` | 选中方式 | 前端列 | str，len=4 | — |
| `zcj` | 最高成绩 | 前端列 | int，len=2 | — |
| `kcfz` | 课程分组 | 前端列 | — | 采样未返回 |
| `sfxz` | 审核状态 | 前端列 | str，len=1 | — |
| `bz` | 学校反馈 | 前端列 | str，len=0 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `cjsj` | — | 仅后端响应 | str，len=19 | — |
| `jfsj` | — | 仅后端响应 | str，len=0 | — |
| `jfzt` | — | 仅后端响应 | str，len=1 | — |
| `jxbdm` | — | 仅后端响应 | str，len=7 | — |
| `kcbh` | — | 仅后端响应 | str，len=7 | — |
| `kcptbh` | — | 仅后端响应 | str，len=1 | — |
| `kcrwdm` | — | 仅后端响应 | str，len=7 | — |
| `lx` | — | 仅后端响应 | str，len=3 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `rwdm` | — | 仅后端响应 | str，len=7 | — |
| `wyfjmc` | — | 仅后端响应 | str，len=0 | — |
| `xmmc` | — | 仅后端响应 | str，len=0 | — |
| `xsdm` | — | 仅后端响应 | str，len=9 | — |

#### `/new/student/xkjs/bmdatas` — 竞赛报名

- 推荐 `Referer` / 来源页：`/new/student/xkjs/bmlist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `jssbdm` | — | 否 |
| `nd` | 年度 | 否 |
| `jsbh` | 竞赛编号 | 否 |
| `jsmc` | 竞赛名称 | 否 |
| `zbdw` | 主办单位 | 否 |
| `cbdw` | 承办单位 | 否 |
| `csdx` | 参赛对象 | 否 |
| `syzymcs` | 主要面向专业 | 否 |
| `csxsmcs` | 参赛形式 | 否 |
| `bmqssj` | 报名时间 | 否 |
| `xsqssj` | 校赛时间 | 否 |
| `ssqssj` | 省赛时间 | 否 |
| `gsqssj` | 国赛时间 | 否 |
| `fzrxms` | 参赛负责任人 | 否 |
| `jslbmc` | 竞赛类别 | 否 |
| `zzdws` | 资助队伍数 | 否 |
| `oldhjqk` | 上一年获奖情况 | 否 |
| `jsmdzynr` | 竞赛目的及主要内容 | 否 |
| `jsfssjap` | 竞赛方式时间安排 | 否 |
| `csjh` | 参赛计划 | 否 |
| `opration` | 报名 | 否 |

#### `/new/student/xkjs/cydatas` — 竞赛报名

- 推荐 `Referer` / 来源页：`/new/student/xkjs/cylist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `jsrydm` | — | 否 |
| `nd` | 年度 | 否 |
| `jsbh` | 竞赛编号 | 否 |
| `jsmc` | 竞赛名称 | 否 |
| `bmqssj` | 报名时间 | 否 |
| `xsqssj` | 校赛时间 | 否 |
| `ssqssj` | 省赛时间 | 否 |
| `gsqssj` | 国赛时间 | 否 |
| `fzrxms` | 参赛负责任人 | 否 |
| `yl` | 预览 | 否 |
| `jsjbmc` | 竞赛级别 | 否 |
| `xsbh` | 学号 | 否 |
| `xsxm` | 姓名 | 否 |
| `jsdwbh` | 竞赛队伍编号 | 否 |
| `jsdwmc` | 竞赛队伍名称 | 否 |
| `lx` | 类型 | 否 |
| `csxs` | 参赛形式 | 否 |
| `zpmc` | 作品名称 | 否 |
| `djteaxms` | 指导教师 | 否 |
| `rynum` | 成员 | 否 |
| `jshjmc` | 竞赛获奖 | 否 |
| `fjnum` | 附件 | 否 |
| `jlnum` | 竞赛奖励 | 否 |
| `sqxf` | 自主实践学分 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsbkbmxx/bmkzdatas` — 补考报名

- 推荐 `Referer` / 来源页：`/new/student/xsbkbmxx/bkbmlist.page`
- 采样：`GET` → HTTP `200`，业务 `code=0`
- 说明：返回非分页业务 JSON（如权限/参数 code 提示）

#### `/new/student/xsbkbmxx/datas` — 补考报名

- 推荐 `Referer` / 来源页：`/new/student/xsbkbmxx/xsbkbmlist.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=1`

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `bkdm` | — | 前端列 | str，len=7 | — |
| `kcmc` | 课程名称 | 前端列 | str，len=6 | — |
| `bkxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `xf` | 学分 | 前端列 | int，len=1 | — |
| `kcbh` | 课程编号 | 前端列 | str，len=7 | — |
| `kcptbh` | 平台编号 | 前端列 | str，len=1 | — |
| `kcdlmc` | 课程大类 | 前端列 | str，len=5 | — |
| `xdfsmc` | 修读方式 | 前端列 | str，len=2 | — |
| `khfsmc` | 考核方式 | 前端列 | str，len=2 | — |
| `oldzcj` | 原成绩 | 前端列 | int，len=2 | — |
| `oldcjbzmc` | 原成绩标志 | 前端列 | str，len=0 | — |
| `ksxzmc` | 考试性质 | 前端列 | str，len=3 | — |
| `kspcmc` | 考试批次 | 前端列 | str，len=0 | — |
| `cjsj` | 创建时间 | 前端列 | str，len=19 | — |
| `bmsj` | 报名时间 | 前端列 | str，len=19 | — |
| `isbm` | 已报名 | 前端列 | str，len=1 | — |
| `bz` | 备注 | 前端列 | str，len=0 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `bkbmdm` | — | 仅后端响应 | str，len=0 | — |
| `bkxqdm` | — | 仅后端响应 | str，len=6 | — |
| `bmlxdm` | — | 仅后端响应 | str，len=0 | — |
| `cjdm` | — | 仅后端响应 | str，len=8 | — |
| `cjfsdm` | — | 仅后端响应 | str，len=2 | — |
| `cjfsmc` | — | 仅后端响应 | str，len=3 | — |
| `dqshjd` | — | 仅后端响应 | str，len=0 | — |
| `genfs` | — | 仅后端响应 | str，len=1 | — |
| `jfsj` | — | 仅后端响应 | str，len=0 | — |
| `jfzt` | — | 仅后端响应 | str，len=1 | — |
| `kspcdm` | — | 仅后端响应 | str，len=0 | — |
| `ksxzdm` | — | 仅后端响应 | str，len=1 | — |
| `lcjteaxm` | — | 仅后端响应 | str，len=2 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `shztdm` | — | 仅后端响应 | str，len=0 | — |
| `xqmc` | — | 仅后端响应 | str，len=11 | — |
| `xsdm` | — | 仅后端响应 | str，len=9 | — |
| `zcj` | — | 仅后端响应 | int，len=2 | — |
| `zxs` | — | 仅后端响应 | int，len=2 | — |

#### `/new/student/xskjbm/datas` — 考级报名

- 推荐 `Referer` / 来源页：`/new/student/xskjbm/`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=2`

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `kjlbmc` | 考级类别 | 前端列 | str，len=7 | — |
| `kjkcmc` | 考级课程 | 前端列 | str，len=8 | — |
| `xnxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `cjsj` | 报名时间 | 前端列 | str，len=19 | — |
| `kssj` | 考试时间 | 前端列 | str，len=19 | — |
| `bmje` | 报名金额 | 前端列 | int，len=2 | — |
| `sfjf` | 是否缴费 | 前端列 | str，len=1 | — |
| `jfsj` | 缴费时间 | 前端列 | str，len=0 | — |
| `bz` | 备注 | 前端列 | str，len=0 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `bmjssj` | — | 仅后端响应 | str，len=19 | — |
| `bmqssj` | — | 仅后端响应 | str，len=19 | — |
| `jfjssj` | — | 仅后端响应 | str，len=19 | — |
| `jfqssj` | — | 仅后端响应 | str，len=19 | — |
| `kjbmdm` | — | 仅后端响应 | str，len=9 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sfzh` | — | 仅后端响应 | str，len=66 | 敏感命名字段，采样未打码 |
| `txpath` | — | 仅后端响应 | str，len=64 | — |
| `xnxqdm` | — | 仅后端响应 | str，len=6 | — |
| `zpsh` | — | 仅后端响应 | str，len=0 | — |

#### `/new/student/xstkxx/datas` — 选退申请

- 推荐 `Referer` / 来源页：`/new/student/xstkxx/`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `sqdm` | 申请代码 | 否 |
| `kcbh` | 课程编号 | 否 |
| `kcmc` | 课程名称 | 否 |
| `jxbmc` | 教学班名称 | 否 |
| `teaxm` | 授课教师 | 否 |
| `jhxs` | 计划学时 | 否 |
| `kkxs` | 开课学时 | 否 |
| `xf` | 学分 | 否 |
| `xdfsmc` | 修读方式 | 否 |
| `kcdlmc` | 课程大类 | 否 |
| `kcrwdm` | 开课编号 | 否 |
| `cjr` | 申请人 | 否 |
| `cjsj` | 申请时间 | 否 |
| `sqtype` | 申请类型 | 否 |
| `sqyy` | 申请原因 | 否 |
| `bz` | 备注 | 否 |
| `filepath` | 附件 | 否 |
| `rdteaxm` | 认定教师 | 否 |
| `shzt` | 审核状态 | 否 |

### 4.4 业务办理：综合与学籍

#### `/new/student/xscjzgx/cjzgxList` — 成绩转换

- 推荐 `Referer` / 来源页：`/new/student/xscjzgx/`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `zhdm` | — | 否 |
| `xnxqmc` | 申请学期 | 否 |
| `ckcmc` | 原课程名称 | 否 |
| `ckcdlmc` | 原课程大类 | 否 |
| `ckcflmc` | 原课程分类 | 否 |
| `czxs` | 原总学时 | 否 |
| `cxf` | 原学分 | 否 |
| `zcj` | 总成绩 | 否 |
| `kcmc` | 转换课程 | 否 |
| `kcptmc` | 转换课程平台 | 否 |
| `kcdlmc` | 转换课程大类 | 否 |
| `kcflmc` | 转换课程分类 | 否 |
| `zxs` | 转换总学时 | 否 |
| `xf` | 转换学分 | 否 |
| `xdfsmc` | 现修读方式 | 否 |
| `ksxzmc` | 现考试性质 | 否 |
| `cjfsmc` | 现成绩方式 | 否 |
| `shztmc` | 审核状态 | 否 |
| `shjg` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xscxxf/datas` — 实践学分

- 推荐 `Referer` / 来源页：`/new/student/xscxxf/list.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=4`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `sbxfdm` | — | 前端列 | str，len=7 | — |
| `xsbh` | 学号 | 前端列 | str，len=10 | — |
| `xsxm` | 姓名 | 前端列 | str，len=3 | — |
| `yxmc` | 院系名称 | 前端列 | str，len=9 | — |
| `zymc` | 专业名称 | 前端列 | str，len=13 | — |
| `bjmc` | 班级名称 | 前端列 | str，len=6 | — |
| `cjr` | 创建人 | 前端列 | str，len=2..5 | — |
| `cjsj` | 创建时间 | 前端列 | str，len=19 | — |
| `xnxqmc` | 学年学期 | 前端列 | str，len=11 | — |
| `xmmc` | 项目名称 | 前端列 | str，len=0..14 | — |
| `xmlxmc` | 项目类型 | 前端列 | str，len=6 | — |
| `xmflmc` | 项目分类 | 前端列 | str，len=5..22 | — |
| `jljbmc` | 奖励级别 | 前端列 | str，len=0 | — |
| `jldjmc` | 奖励等级 | 前端列 | str，len=0 | — |
| `sqxf` | 申请学分 | 前端列 | float，len=3 | — |
| `rdxf` | 认定学分 | 前端列 | float，len=3 | — |
| `xs` | 学时 | 前端列 | str，len=0 | — |
| `zcj` | 总成绩 | 前端列 | str，len=0 | — |
| `bz` | 备注 | 前端列 | str，len=0..15 | — |
| `fjnum` | 附件 | 前端列 | str，len=0 | — |
| `shztdm` | 审核状态 | 前端列 | str，len=1 | — |
| `shjgsm` | 审核结果 | 前端列 | — | 采样未返回 |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `dqshjd` | — | 仅后端响应 | str，len=1 | — |
| `lastshr` | — | 仅后端响应 | str，len=0 | — |
| `lastshsj` | — | 仅后端响应 | str，len=0 | — |
| `lastshyj` | — | 仅后端响应 | str，len=0 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sfyxjssb` | — | 仅后端响应 | str，len=1 | — |
| `sfyxxssb` | — | 仅后端响应 | str，len=1 | — |
| `shztmc` | — | 仅后端响应 | str，len=4 | — |

#### `/new/student/xscxxf/zhdatas` — 实践学分

- 推荐 `Referer` / 来源页：`/new/student/xscxxf/zhlist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `zhsqdm` | — | 否 |
| `xnxqmc` | 学年学期 | 否 |
| `kcbh` | 课程编号 | 否 |
| `kcmc` | 课程名称 | 否 |
| `kcdlmc` | 转换后课程大类 | 否 |
| `kcflmc` | 转换后课程分类 | 否 |
| `kcxf` | 课程学分 | 否 |
| `cxxfxx` | 创新学分信息 | 否 |
| `shztdm` | 审核 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `rdcj` | 课程认定成绩 | 否 |
| `cjfsmc` | 成绩方式 | 否 |

#### `/new/student/xshksq/datas` — 缓考申请

- 推荐 `Referer` / 来源页：`/new/student/xshksq/xshksqlist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `hkdm` | — | 否 |
| `xnxqmc` | 开课学期 | 否 |
| `xsbh` | 学号 | 否 |
| `xsxm` | 姓名 | 否 |
| `kcmc` | 课程名称 | 否 |
| `zxs` | 总学时 | 否 |
| `kkyxmc` | 开课学院 | 否 |
| `rdteaxm` | 认定教师 | 否 |
| `sqsj` | 申请时间 | 否 |
| `sqyymc` | 申请原因 | 否 |
| `sqyy` | 备注说明 | 否 |
| `rdyj` | 认定意见 | 否 |
| `filepath` | 附件 | 否 |
| `shztdm` | 审核状态 | 否 |
| `shjg` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsjyhzsq/datas` — 结业换证

- 推荐 `Referer` / 来源页：`/new/student/xsjyhzsq/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `sqdm` | — | 否 |
| `xnxqmc` | 学年学期 | 否 |
| `sqsm` | 申请说明 | 否 |
| `filepath` | 附件 | 否 |
| `shztdm` | 审核 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsmtsq/datas` — 免听申请

- 推荐 `Referer` / 来源页：`/new/student/xsmtsq/xsmtsqlist.page`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=1`

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `mtdm` | — | 前端列 | str，len=9 | — |
| `xnxqmc` | 开课学期 | 前端列 | str，len=11 | — |
| `xsbh` | 学号 | 前端列 | str，len=10 | — |
| `xsxm` | 姓名 | 前端列 | str，len=3 | — |
| `kcmc` | 免听课程 | 前端列 | str，len=7 | — |
| `zxs` | 总学时 | 前端列 | int，len=2 | — |
| `jxbmc` | 教学班 | 前端列 | str，len=20 | — |
| `bz` | 申请原因 | 前端列 | str，len=28 | — |
| `filepath` | 附件 | 前端列 | str，len=0 | — |
| `cjsj` | 申请时间 | 前端列 | str，len=19 | — |
| `rdzt` | 认定状态 | 前端列 | str，len=1 | — |
| `rdyj` | 认定意见 | 前端列 | str，len=2 | — |
| `shztdm` | 审核状态 | 前端列 | str，len=1 | — |
| `shjgsm` | 审核结果 | 前端列 | — | 采样未返回 |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `dqshjd` | — | 仅后端响应 | str，len=1 | — |
| `fname` | — | 仅后端响应 | str，len=0 | — |
| `lastshr` | — | 仅后端响应 | str，len=0 | — |
| `lastshsj` | — | 仅后端响应 | str，len=0 | — |
| `lastshyj` | — | 仅后端响应 | str，len=0 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `shztmc` | — | 仅后端响应 | str，len=4 | — |

#### `/new/student/xsmxsq/datas` — 免修申请

- 推荐 `Referer` / 来源页：`/new/student/xsmxsq/xsmxsqlist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `mxdm` | — | 否 |
| `xsbh` | 学号 | 否 |
| `xsxm` | 姓名 | 否 |
| `rwdm` | 任务代码 | 否 |
| `mxlxmc` | 免修类型 | 否 |
| `xnxqmc` | 申请学期 | 否 |
| `kcmc` | 课程名称 | 否 |
| `zxs` | 总学时 | 否 |
| `xf` | 学分 | 否 |
| `xdfsmc` | 修读方式 | 否 |
| `yxkcmcs` | 替代课程 | 否 |
| `yxkcxdfsmcs` | 修读方式 | 否 |
| `mxqkmc` | 免修情况 | 否 |
| `sqsj` | 申请时间 | 否 |
| `bz` | 备注 | 否 |
| `filepath` | 附件 | 否 |
| `shztmc` | 审核状态 | 否 |
| `shjgsm` | 审核结果说明 | 否 |
| `operation` | 操作 | 否 |

#### `/new/student/xsqjsq/datas` — 请假申请

- 推荐 `Referer` / 来源页：`/new/student/xsqjsq`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=5`
- 主文档：已在 [README.md](../README.md) 中收录

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `sqdm` | — | 前端列 | str，len=8 | — |
| `xsbh` | 学号 | 前端列 | str，len=10 | — |
| `xsxm` | 姓名 | 前端列 | str，len=3 | — |
| `qjlxdm` | 请假类型 | 前端列 | str，len=2 | — |
| `sflx` | 是否离校 | 前端列 | str，len=1 | — |
| `sfxwzs` | 是否校外住宿 | 前端列 | str，len=1 | — |
| `qsrq` | 请假起始日期 | 前端列 | str，len=10 | — |
| `qsjcdm` | 起始节次(包含) | 前端列 | str，len=2 | — |
| `jsrq` | 请假结束日期 | 前端列 | str，len=10 | — |
| `jsjcdm` | 结束节次(包含) | 前端列 | str，len=2 | — |
| `ts` | 天数 | 前端列 | float，len=3 | — |
| `qjxss` | 请假学时数 | 前端列 | str，len=1 | — |
| `teaxm` | 带队教师 | 前端列 | str，len=0 | — |
| `bz` | 备注 | 前端列 | str，len=4..9 | — |
| `filepath` | 附件 | 前端列 | str，len=0..64 | — |
| `cjsj` | 申请时间 | 前端列 | str，len=19 | — |
| `shztdm` | 审核状态 | 前端列 | str，len=1 | — |
| `shjgsm` | 审核结果说明 | 前端列 | str，len=1..2 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `bjdm` | — | 仅后端响应 | str，len=9 | — |
| `bjmc` | — | 仅后端响应 | str，len=6 | — |
| `dqshjd` | — | 仅后端响应 | str，len=1 | — |
| `dqszj` | — | 仅后端响应 | int，len=4 | — |
| `fileext` | — | 仅后端响应 | str，len=0..3 | — |
| `filename` | — | 仅后端响应 | str，len=0..53 | — |
| `jssj` | — | 仅后端响应 | str，len=8 | — |
| `qjlxmc` | — | 仅后端响应 | str，len=2 | — |
| `qssj` | — | 仅后端响应 | str，len=8 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sfxj` | — | 仅后端响应 | str，len=1 | — |
| `teaqr` | — | 仅后端响应 | str，len=1 | — |
| `xsdm` | — | 仅后端响应 | str，len=9 | — |
| `yxdm` | — | 仅后端响应 | str，len=9 | — |
| `yxmc` | — | 仅后端响应 | str，len=9 | — |
| `zymc` | — | 仅后端响应 | str，len=13 | — |

#### `/new/student/xsxjydsq/datas` — 学籍变动

- 推荐 `Referer` / 来源页：`/new/student/xsxjydsq/`
- 采样：`GET` → HTTP `200`，容器 `rows_list`，采样 `total=1`

| 字段名 | 前端列标题 | 来源 | 采样类型/长度 | 说明 |
|---|---|---|---|---|
| `yddm` | — | 前端列 | str，len=7 | — |
| `ydlbmc` | 异动类别 | 前端列 | str，len=2 | — |
| `ydyymc` | 异动原因 | 前端列 | str，len=2 | — |
| `ydmx` | 异动明细 | 前端列 | str，len=0 | — |
| `cjsj` | 申请时间 | 前端列 | str，len=19 | — |
| `sqxzhtml` | 申请须知 | 前端列 | str，len=0 | — |
| `shztmc` | 审核状态 | 前端列 | str，len=4 | — |
| `shjgsm` | 审核结果说明 | 前端列 | str，len=0 | — |
| `sbfjnum` | 附件 | 前端列 | int，len=1 | — |
| `jzzqfilepath` | 家长知情同意书 | 前端列 | str，len=0 | — |
| `opration` | 操作 | 前端列 | — | 采样未返回 |
| `bjdm` | — | 仅后端响应 | str，len=9 | — |
| `dqshjd` | — | 仅后端响应 | str，len=1 | — |
| `isclsj` | — | 仅后端响应 | int，len=1 | — |
| `isdy` | — | 仅后端响应 | str，len=1 | — |
| `jzzqfileext` | — | 仅后端响应 | str，len=0 | — |
| `jzzqfilename` | — | 仅后端响应 | str，len=0 | — |
| `lastshr` | — | 仅后端响应 | str，len=0 | — |
| `lastshsj` | — | 仅后端响应 | str，len=0 | — |
| `lastshyj` | — | 仅后端响应 | str，len=0 | — |
| `rownum_` | — | 仅后端响应 | int，len=1 | — |
| `sbfileext` | — | 仅后端响应 | str，len=0 | — |
| `sbfilename` | — | 仅后端响应 | str，len=0 | — |
| `sbfilepath` | — | 仅后端响应 | str，len=0 | — |
| `sfydgq` | — | 仅后端响应 | int，len=1 | — |
| `shztdm` | — | 仅后端响应 | str，len=1 | — |
| `xsyxdm` | — | 仅后端响应 | str，len=9 | — |
| `ydjzrq` | — | 仅后端响应 | str，len=0 | — |
| `ydrq` | — | 仅后端响应 | str，len=23 | — |
| `ydsm` | — | 仅后端响应 | str，len=19 | — |
| `zjdfileext` | — | 仅后端响应 | str，len=0 | — |
| `zjdfilename` | — | 仅后端响应 | str，len=0 | — |
| `zjdfilepath` | — | 仅后端响应 | str，len=0 | — |

### 4.5 业务办理：实习见习

#### `/new/student/sxjssq/datas` — 实习结束

- 推荐 `Referer` / 来源页：`/new/student/sxjssq`
- 采样：`POST` → HTTP `200`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `jssqdm` | — | 否 |
| `sxdwmc` | 实习单位 | 否 |
| `xnzdjsxm` | 指导教师 | 否 |
| `filepath` | 申请材料 | 否 |
| `cjsj` | 申请时间 | 否 |
| `rdzt` | 认定状态 | 否 |
| `rdrxm` | 认定人 | 否 |
| `shztdm` | 审核 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xssxap/xssxapData` — 实习任务

- 推荐 `Referer` / 来源页：`/new/student/xssxap`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `xsapdm` | — | 是 |
| `xnxqmc` | 学年学期 | 否 |
| `kcmc` | 课程名称 | 否 |
| `sxdwmc` | 单位 | 否 |
| `dz` | 地址 | 否 |
| `sxlxmc` | 实习类型 | 否 |
| `sxfsmc` | 实习方式 | 否 |
| `sxgw` | 实习岗位 | 否 |
| `zwlbmc` | 职位类别 | 否 |
| `sxrwmc` | 实习任务 | 否 |
| `bz` | 备注 | 否 |
| `fdyxm` | 辅导员 | 否 |
| `xnzdjsxm` | 指导教师 | 否 |
| `xwzdjsxm` | 校外带教教师 | 否 |
| `qsrq` | 起始日期 | 否 |
| `jsrq` | 结束日期 | 否 |
| `qssj` | 起始时间 | 否 |
| `jssj` | 结束时间 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xszzlx/datas` — 自主联系

- 推荐 `Referer` / 来源页：`/new/student/xszzlx/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `zzdm` | — | 否 |
| `sxrwmc` | 实习任务 | 否 |
| `sxdw` | 实习单位 | 否 |
| `sxdz` | 实习地址 | 否 |
| `fzrxm` | 指导教师（辅导员） | 否 |
| `kcmc` | 课程名称 | 否 |
| `qsrq` | 日期 | 否 |
| `qssj` | 时间 | 否 |
| `dwlbmc` | 单位性质 | 否 |
| `dwjbmc` | 单位级别 | 否 |
| `sfysxzrx` | 是否有实习责任险 | 否 |
| `sfyrsywx` | 是否有人身意外险 | 否 |
| `sfsxyjpx` | 是否进行实习安全教育培训 | 否 |
| `sfqdsfxy` | 是否签订实习三方协议 | 否 |
| `sfyaqyjya` | 是否有安全应急预案 | 否 |
| `sfszfnsxjd` | 是否数智赋能实习基地 | 否 |
| `sfhwsxjd` | 是否海外实习基地 | 否 |
| `sfxjysjd` | 是否校级及以上实习基地 | 否 |
| `sxbc` | 实习报酬 | 否 |
| `sxgw` | 实习岗位 | 否 |
| `sqyy` | 申请原因 | 否 |
| `cjsj` | 申请时间 | 否 |
| `sqfilepath` | 申请附件 | 否 |
| `shfilepath` | 审批附件 | 否 |
| `rdzt` | 认定状态 | 否 |
| `rdrxm` | 认定人 | 否 |
| `shztdm` | 审核状态 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `rz` | 日志 | 否 |
| `opration` | 操作 | 否 |

### 4.6 业务办理：创新项目

#### `/new/student/xsktbgsq/datas` — 变更申请

- 推荐 `Referer` / 来源页：`/new/student/xsktbgsq/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `ktdm` | — | 是 |
| `xnxqmc` | 学年学期 | 否 |
| `ktbh` | 项目编号 | 否 |
| `ktmc` | 项目名称 | 否 |
| `ktpcmc` | 批次名称 | 否 |
| `ktjj` | 项目简介 | 否 |
| `shztdm` | 审核状态 | 否 |
| `jtsj` | 是否结题 | 否 |
| `isbg` | 申请变更时间 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsktbxsq/datas` — 报销申请

- 推荐 `Referer` / 来源页：`/new/student/xsktbxsq/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `bxdm` | — | 否 |
| `ktbh` | 项目编号 | 否 |
| `ktmc` | 项目名称 | 否 |
| `je` | 报销金额 | 否 |
| `yt` | 用途说明 | 否 |
| `filepath` | 材料说明 | 否 |
| `cjsj` | 申请时间 | 否 |
| `bz` | 其他说明 | 否 |
| `yhzh` | 银行账号 | 否 |
| `shztmc` | 审核状态 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsktcgsb/datas` — 成果申报

- 推荐 `Referer` / 来源页：`/new/student/xsktcgsb/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `cgsqdm` | — | 否 |
| `ktbh` | 项目编号 | 否 |
| `ktmc` | 项目名称 | 否 |
| `cglxmc` | 成果类型 | 否 |
| `fz` | 分数 | 否 |
| `bz` | 成果说明 | 否 |
| `filepath` | 材料说明 | 否 |
| `cjsj` | 申请时间 | 否 |
| `shztmc` | 审核状态 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsktjtsq/datas` — 结题申请

- 推荐 `Referer` / 来源页：`/new/student/xsktjtsq/list.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `jtdm` | — | 否 |
| `ktbh` | 项目编号 | 否 |
| `ktmc` | 项目名称 | 否 |
| `jtlxmc` | 结题成果类型 | 否 |
| `bz` | 结题说明 | 否 |
| `qtfilename` | 结题成果 | 否 |
| `jtbgfilename` | 结题报告 | 否 |
| `cjsj` | 申请时间 | 否 |
| `teaxm` | 认定教师 | 否 |
| `shztdm` | 审核状态 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsktsb/cyktdatas` — 大创申报

- 推荐 `Referer` / 来源页：`/new/student/xsktsb/cyktlist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `ktdm` | — | 否 |
| `nd` | 年度 | 否 |
| `xnxqmc` | 学年学期 | 否 |
| `ktpcmc` | 批次名称 | 否 |
| `glyxmc` | 管理院系(基地) | 否 |
| `ktbh` | 项目编号 | 否 |
| `ktmc` | 项目名称 | 否 |
| `xmlbmc` | 项目类别 | 否 |
| `xmlxmc` | 项目类型 | 否 |
| `sbjbmc` | 申报等级 | 否 |
| `qsrq` | 起始时间 | 否 |
| `jsrq` | 结束时间 | 否 |
| `ycglxmc` | 成果类型 | 否 |
| `xkmlmc` | 项目所属专业代码(四位代码) | 否 |
| `sbje` | 申报金额 | 否 |
| `ktjj` | 项目简介 | 否 |
| `xmssmd` | 项目实施的目的、意义 | 否 |
| `ycglxjfw` | 预成果类型（交付物） | 否 |
| `jfys` | 经费预算 | 否 |
| `xxktgtj` | 学校可以提供的条件 | 否 |
| `zdjsxms` | 指导教师 | 否 |
| `xxrs` | 限选/认定 | 否 |
| `xtqssj` | 选题时间 | 否 |
| `xtjssj` | 选题结束时间 | 否 |
| `sbmbfilename` | 申报书模板 | 否 |
| `filename` | 申报附件 | 否 |
| `sffzr` | 是否负责人 | 否 |
| `cyrdzt` | 成员认定状态 | 否 |
| `rdzt` | 项目认定状态 | 否 |
| `shztdm` | 审核状态 | 否 |
| `shjgsm` | 审核结果 | 否 |
| `sflx` | 立项 | 否 |
| `rwsfilename` | 任务书 | 否 |
| `zjmbfilename` | 中检模板 | 否 |
| `zqjcdm` | 中检附件 | 否 |
| `zqjcsm` | 中检说明 | 否 |
| `zjrdzt` | 中检认定状态 | 否 |
| `zjshztdm` | 中检状态 | 否 |
| `zjjgsm` | 中检结果 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsktsb/ktzkdatas` — 大创申报

- 推荐 `Referer` / 来源页：`/new/student/xsktsb/ktzklist.page`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `xsxtdm` | — | 否 |
| `nd` | 年度 | 否 |
| `xnxqmc` | 学年学期 | 否 |
| `ktpcmc` | 批次名称 | 否 |
| `glyxmc` | 管理院系(基地) | 否 |
| `ktbh` | 项目编号 | 否 |
| `ktmc` | 项目名称 | 否 |
| `xmlbmc` | 项目类别 | 否 |
| `xmlxmc` | 项目类型 | 否 |
| `sbjbmc` | 申报等级 | 否 |
| `qsrq` | 起始时间 | 否 |
| `jsrq` | 结束时间 | 否 |
| `ycglxmc` | 预成果类型 | 否 |
| `xkmlmc` | 项目所属专业代码(四位代码) | 否 |
| `sbje` | 申报金额 | 否 |
| `ktjj` | 项目简介 | 否 |
| `xmssmd` | 项目实施的目的、意义 | 否 |
| `ycglxjfw` | 预成果类型（交付物） | 否 |
| `jfys` | 经费预算 | 否 |
| `xxktgtj` | 学校可以提供的条件 | 否 |
| `zdjsxms` | 指导教师 | 否 |
| `xxrs` | 限选/认定 | 否 |
| `cynum` | 参选 | 否 |
| `xtqssj` | 选题开始时间 | 否 |
| `xtjssj` | 选题结束时间 | 否 |
| `opration` | 操作 | 否 |

### 4.7 评价、反馈与评选

#### `/new/student/jxfk/xsbjfkfyData` — 反馈附议

- 推荐 `Referer` / 来源页：`/new/student/jxfk/fkfy.page`
- 采样：`POST` → HTTP `200`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `fkdm` | — | 否 |
| `wjbh` | 反馈编号 | 否 |
| `fklbmc` | 反馈类别 | 否 |
| `wjmc` | 反馈问卷 | 否 |
| `fyrs` | 班级人数/附议人数 | 否 |
| `fkdf` | 反馈答复 | 否 |
| `filepath` | 学生附件 | 否 |
| `fj` | 回复附件 | 否 |
| `shztdm` | 反馈状态 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/teapj/pjDatas` — 结课评价

- 推荐 `Referer` / 来源页：`/new/student/teapj/jkList.page`、`/new/student/teapj`
- 采样：`POST` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 主文档：已在 [README.md](../README.md) 中收录
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `teabh` | 教师编号 | 否 |
| `teaxm` | 教师姓名 | 否 |
| `kcmc` | 课程 | 否 |
| `jxhjmc` | 教学环节 | 否 |
| `jkrq` | 结课日期 | 否 |
| `pj` | 评价 | 否 |

#### `/new/student/teapj/zpPjDatas` — 结课评价

- 推荐 `Referer` / 来源页：`/new/student/teapj/zpList.page`、`/new/student/teapj`
- 采样：`POST` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `teabh` | 教师编号 | 否 |
| `teaxm` | 教师姓名 | 否 |
| `kcmc` | 课程 | 否 |
| `jxhjmc` | 教学环节 | 否 |
| `jkrq` | 结课日期 | 否 |
| `pj` | 评价 | 否 |

#### `/new/student/wjdc/xswjdcData` — 问卷调查

- 推荐 `Referer` / 来源页：`/new/student/wjdc`
- 采样：`GET` → HTTP `200`，容器 `empty_rows`，采样 `total=0`
- 说明：接口正常返回，当前默认条件下 0 行记录（或非字典行列表），字段结构见 columns 前端列定义

| 字段名 | 前端列标题 | 前端隐藏 |
|---|---|---|
| `kfwjdm` | — | 否 |
| `kfwjmc` | 开放问卷名称 | 否 |
| `wjbh` | 问卷编号 | 否 |
| `wjmc` | 问卷名称 | 否 |
| `pjqssj` | 评价起始时间 | 否 |
| `pjjssj` | 评价结束时间 | 否 |
| `fjnum` | 附件 | 否 |
| `opration` | 操作 | 否 |

#### `/new/student/xsyxteapx/listTeaxx` — 教师评选

- 推荐 `Referer` / 来源页：`/new/student/xsyxteapx`
- 采样：`GET` → HTTP `500`
- 说明：HTML 片段搜索接口（非 JSON 表格，返回教师卡片片段，前端 doSearch 需选定学期）

---

## 5. 客户端日志与缓存脱敏提示

只读采样发现以下接口的响应中包含敏感命名字段。开发客户端或调试工具时，建议避免将原始 JSON 响应直接打印到日志或明文持久化，并在展示层按需脱敏：

| 接口路径 | 所属模块 | 响应带 `*` 掩码字段 | 采样非空且未打码的敏感命名字段 |
|---|---|---|---|
| `/new/student/xjkpxx/jtcyxxDatas` | 学籍卡片 | — | `jtcylxdh` |
| `/new/student/xskjbm/datas` | 考级报名 | — | `sfzh` |
| `/new/student/xskjcj/datas` | 考级成绩 | — | `sfzh` |
| `/new/student/xstccj/datas` | 体测成绩 | `sfzh`, `xsly` | `csrq`, `jtdz` |

> 注：上表仅依据字段名与默认采样响应特征整理，未记录任何真实字段值；不同学校/版本或不同数据状态下脱敏行为可能不同。

---

## 6. 已知边界与特殊接口

- **选课报名 `/new/student/xsxk/`**：为选课批次容器页；非选课开放期间服务端渲染无可用批次链接，具体选课 SPA 接口见 [README.md §4.8](../README.md#48-选课xsxk)。
- **教师评选 `/new/student/xsyxteapx/listTeaxx`**：非 JSON 表格接口，而是返回教师卡片 HTML 片段；前端 `doSearch` 依赖选定学期参数，无参 `GET` 会返回 `HTTP 500`。
- **操作日志 `/new/student/xsczrz/datas`**：默认无参查询易出现读取超时，为保护服务端不建议并发或反复重试；字段可先参考本文档第 4 节的前端列定义。
- **课表与校历依赖参数**：`/new/student/xsgrkb/getCalendarWeekDatas` 与 `/new/student/xsgrkb/getBjCalendarWeekDatas` 无参采样返回业务 `code=-1`，需携带 `xnxqdm`/`zc`/`d1`/`d2`（班级课表另需 `bjdm` 等，见 [README.md §4.2](../README.md#42-课表)）；`/new/xlxx/data` 返回校历业务 JSON（`code=0`）。
- **成绩转换接口区分**：成绩转换菜单页的表格接口为 `/new/student/xscjzgx/cjzgxList`，与 [README.md §4.10](../README.md#410-成绩更正转换成绩) 中用于读取课程转换后成绩的 `/new/student/xscjzgx/xncjList` 职责不同。
- **补考报名控制接口**：`/new/student/xsbkbmxx/bmkzdatas` 返回非分页业务 JSON（`code=0`，权限/参数提示）。
