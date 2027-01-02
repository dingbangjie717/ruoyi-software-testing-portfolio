# 若依后台管理系统 · 软件测试作品集

>
> 在线浏览：https://dingbangjie717.github.io/ruoyi-software-testing-portfolio/
> GitHub 仓库：https://github.com/dingbangjie717/ruoyi-software-testing-portfolio


## 一、一句话概览

以不分离版若依后台管理系统（RuoYi v4.8.4）为被测对象，完整走过「需求/计划 → 用例设计 → 冒烟 →
功能执行 → 缺陷定性与跟踪 → 接口测试 → 回归与数据自洽报告」全流程，产出一套可打开、可复现、可当场讲解的测试交付包。

| 指标 | 数值 | 说明 |
| --- | --- | --- |
| 功能测试用例 | **61 条** | P0 23 / P1 29 / P2 9，覆盖登录认证等 11 个模块 |
| 冒烟测试用例 | **20 条** | `TC-SMOKE-001~020`，主流程提测准入 |
| 接口测试用例 | **14 条** | `TC-API-001~014`，Postman + Cookie 会话鉴权 + 断言 |
| 功能执行结果 | **60 Pass / 1 Fail，98.4%** | 执行率 100%，有条件通过 |
| 缺陷核查记录 | **3 条 → 1 真 + 2 非缺陷** | 逐条对照源码排误报，不硬凑缺陷数 |
| 学习操作卡 | **15 天 × 2 格式 = 30 份** | HTML 可勾选自动保存 + 纯文本速查 |

## 二、目录结构

```
.
├── index.html                         # 可视化作品集首页（可直接开 GitHub Pages）
├── README.md                          # 本文件
├── 01-测试计划与报告/
│   ├── 若依管理系统-测试计划.html/速查.txt       # 正式测试计划 v1.0（11 章 + 附录）
│   ├── 若依管理系统-冒烟测试计划.html/速查.txt   # 冒烟范围与准入策略
│   ├── 若依管理系统-测试报告.html/速查.txt       # 基于 61 条实测的数据自洽报告
│   └── software-testing-15day-plan.html / 速查  # 15 天学习准备计划
├── 02-测试用例与缺陷跟踪/
│   ├── 若依管理系统-冒烟测试用例集.xlsx   # 20 条冒烟用例
│   ├── 若依管理系统-测试用例集.xlsx       # 4 sheet：61 功能用例 / 覆盖统计 / 设计方法 / 14 接口用例
│   └── 若依管理系统-缺陷跟踪表.xlsx       # 15 字段 + 3 条实测核查 + 填写规范
├── 03-15天学习操作卡/                  # Day1~Day15，HTML + txt 共 30 份
└── 简历/                              # 软件测试方向一页简历
```

## 三、交付物索引（建议阅读顺序）

1. **[测试计划](01-测试计划与报告/若依管理系统-测试计划.html)** —— 范围、19 个 Controller、P0–P3 优先级、准出标准、编号规范 `TC-模块-三位序号`。
2. **[冒烟测试计划](01-测试计划与报告/若依管理系统-冒烟测试计划.html)** + **[冒烟用例集 20 条](02-测试用例与缺陷跟踪/若依管理系统-冒烟测试用例集.xlsx)** —— 提测准入与主流程验证。
3. **[功能测试用例集 61 条](02-测试用例与缺陷跟踪/若依管理系统-测试用例集.xlsx)** —— 含前置条件、步骤、数据、预期、实际结果、缺陷编号；`覆盖统计`、`设计方法与依据`、`接口用例` 三个附表。
4. **[缺陷跟踪表](02-测试用例与缺陷跟踪/若依管理系统-缺陷跟踪表.xlsx)** —— BUG-001 真缺陷与 BUG-002/003 非缺陷留痕，15 字段填写规范。
5. **[测试报告](01-测试计划与报告/若依管理系统-测试报告.html)** —— 60/1、98.4%、有条件通过；准出判定逐条对照计划第 8 节。
6. **[15 天操作卡](03-15天学习操作卡/)** —— 环境搭建、测试基础、黑盒四法、HTTP/Postman、接口断言、MySQL 核对、回归、报告、面试口径全流程。

## 四、设计方法与预期依据

- **黑盒五法**：等价类划分、边界值分析、判定表、场景法、错误推测；每条预期以页面提示文案与后端校验源码为准，可判定、不凭感觉。
- **接口六维度**：请求方法与 URL、Header、参数、预期响应（HTTP 码 + `code`/`msg`）、鉴权分支、Postman `Tests` 断言。
- **不分离版鉴权特点**：Shiro Session + `JSESSIONID` Cookie，无 JWT；业务成功看响应体 `code=0`（HTTP 可能仍为 200）；未登录/越权返回 JSON 需带 `X-Requested-With: XMLHttpRequest` 与 `Accept: application/json`。
- **缺陷先排误报**：3 条初始 Fail 逐条对照源码核查——`TC-DICT-001` 为新增字典类型后前端 NPE（真缺陷）；`TC-USER-010`（`specialSign` 正则 `/^[^<>"'\|]+$/`，`@/#/!` 合法）与 `TC-NOTICE-002`（仅标题必填、内容可空）为用例预期写错，修正并复判 Pass。
- **删除语义核对**：用户/角色为逻辑删除 `del_flag='2'`、菜单为物理删除，均属设计预期，非缺陷。

## 五、环境复现

被测系统：**RuoYi v4.8.4 不分离版**（Thymeleaf 内嵌前端 + Ehcache，**不需要 Redis / Node / ruoyi-ui**）。

```bash
# 1. 前置：JDK 17+（Java 21 已验证）、Maven、MySQL 8
# 2. 建库并导入脚本
CREATE DATABASE ruoyi DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
#    导入 sql/ry_20261117.sql 与 sql/quartz.sql
# 3. 修改 ruoyi-admin/src/main/resources/application-druid.yml
#    master.password 改为本机 MySQL root 密码
# 4. 运行 RuoYiApplication（默认端口 80，占用可在 application.yml 改 8080）
# 5. 浏览器访问 http://localhost ，账号 admin / admin123
#    验证码校验可在本地临时关闭以便复现接口用例；测试数据按 test_ 前缀清理
```


*所有 HTML / 操作卡均可在浏览器直接打开；xlsx 可用 Excel / WPS / LibreOffice 打开。*
