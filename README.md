# server-projects

个人服务器测试环境的项目集合（monorepo）。每个子目录一个独立系统，统一放这里方便备份、追溯和横向对比。

## 目录结构

| 目录 | 系统 | 技术栈 | 状态 | 端口 |
|---|---|---|---|---|
| `moodle-docker/` | Moodle LMS（在线培训 / 课程学习） | Moodle 5.3 LTS · Docker（php-apache 8.3 + MariaDB 11.4 + cron） | 已部署，可停可启 | 8080 |
| `xzs-mysql/` | 学之思考试系统（在线考试 / 刷题） | Spring Boot 2.1.6 · JDK 8 · Vue2 · Node 16 · MySQL 8 | 已部署，可停可启 | 8000 |
| `minimall/` | 其他项目（暂未纳入仓库） | — | 仅本地 | — |

## 运行环境

- 虚拟机：Ubuntu 26.04（VMware NAT），用户 `donis_00`，IP 见内部记录
- Docker 29.x + Docker Compose v2；镜像源 DaoCloud 优先
- 公共容器（跑 minimall）：`Donis_sql`(MySQL 8.4, 3306)、`Donis_pg`(PostgreSQL 17, 5432)、`Donis_redis`(6379)
- 外网访问：樱花 Frp TCP 隧道 + 自动 HTTPS（详见各项目文档）

## 快速启动

### Moodle

```bash
cd ~/projects/moodle-docker
docker compose up -d          # 停止：docker compose stop
```

- 访问：`/admin` 管理端、`/student` …（Moodle 自带）
- 重置管理员密码：`docker compose exec moodle php /var/www/moodle/admin/cli/reset_password.php`
- 数据位置：Docker 卷 `moodle_dbdata`（数据库）+ `moodle-code`、`moodledata` 卷
- 坑：wwwroot 必须等于实际访问地址；改地址后用 `sed` 直接改 config.php（`admin/cli/cfg.php` 改不动已写死的值），反代 HTTPS 场景需 `$CFG->sslproxy = true`

### xzs（学之思）

```bash
cd ~/projects/xzs-mysql
nohup java -Duser.timezone=Asia/Shanghai -jar -Dspring.profiles.active=prod \
  source/xzs/target/xzs-3.9.0.jar \
  --spring.datasource.username=xzs --spring.datasource.password=<数据库密码> \
  > start.log 2>&1 &
```

- 访问：`http://<主机>:8000/student`（学生）、`/admin`（管理端）；默认账号 `student / 123456`、`admin / 123456`
- 数据库：`Donis_sql` 里的 `xzs` 库（账号 `xzs`）
- 构建要求：**JDK 8**（temurin-8）+ **Node 16**（`~/node16`）；node-sass 二进制镜像 `https://npmmirror.com/mirrors/node-sass`
- 坑：SQL 导入要 `sed '/CREATE DATABASE/d' xzs-mysql.sql | mysql ...`（原文件自带建库语句会撞库）；`mysql -p` 不能和 `< 文件` 连用

## 约定

- **不提交密码/密钥**：`.env` 已在 .gitignore；配置文件里写 `<占位符>`，真实值放本地
- **端口分配**：moodle 8080、xzs 8000，新测试系统建议从 8100 起
- **新增系统**：
  ```bash
  cd ~/projects && git add 新目录 && git commit -m "add: xxx系统" && git push
  ```
- 依赖/构建产物不入库：`node_modules/`、`target/`、`*.jar`、日志目录均已 ignore

## 选型备忘（2026-12）

- 培训学习（课件/视频/进度跟踪/证书）→ **Moodle** 全包
- 刷题考试（错题本/固定/时段试卷，轻快）→ **xzs**；其"视频课堂/班级"是商业版功能
- 结论倾向：Moodle 做培训主力，xzs 当刷题补充；视试用结果取舍
