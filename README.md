# educDjangoProject

[English version](#english)

一个用于学习和练习 Django 的教育平台项目，涵盖在线课程、课程内容管理、学生选课，以及课程内实时聊天。

> 这是个人学习项目，参考书名目前已无法确认，因此不标注未经核实的书名或作者。项目采用 Django 3.2；运行时需要配置 Redis 和 Memcached。

## 功能简介

- 按主题浏览课程和课程详情
- 教师/课程创建者管理课程、模块及其顺序
- 支持文本、视频、图片和文件等课程内容
- 学生注册、加入课程并查看已选课程
- 基于 Django Channels 和 WebSocket 的课程聊天室
- Django REST Framework 课程 API
- Memcached 缓存及 Redis channel layer

## 技术栈

- Python、Django 3.2
- Django REST Framework
- Django Channels、WebSocket、Redis
- SQLite（默认数据库）
- Memcached
- HTML、CSS

## 项目结构

```text
.
├── README.md
└── chatProject/
    └── mychat/
        ├── chat/       # 课程聊天室
        ├── courses/    # 课程、模块、内容和 API
        ├── students/   # 学生注册、选课和课程页面
        ├── mychat/     # Django 配置、URL、ASGI 路由
        └── manage.py
```

## 本地运行

### 环境准备

需要 Python，以及本地运行的 Redis 和 Memcached。默认连接地址为 Redis `127.0.0.1:6379`、Memcached `127.0.0.1:11211`；修改地址请编辑 `chatProject/mychat/mychat/settings.py`。

```bash
cd chatProject/mychat
python -m venv .venv
```

激活虚拟环境：

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

仓库没有依赖锁定文件。安装主要依赖：

```bash
python -m pip install "Django==3.2.*" "channels[daphne]" channels-redis djangorestframework django-embed-video django-braces django-memcache-status pymemcache
```

如果运行时提示缺少其他包，请按错误信息补装，并考虑将确认后的版本记录到 `requirements.txt`。

### 初始化数据库和数据

```bash
python manage.py migrate
python manage.py createsuperuser
```

可选：导入课程主题数据。fixture 位于 `courses/fixtures/subjects.json`：

```bash
python manage.py loaddata subjects.json
```

### 启动

确认 Redis 和 Memcached 已启动后运行：

```bash
python manage.py runserver
```

访问 <http://127.0.0.1:8000/>；管理后台位于 <http://127.0.0.1:8000/admin/>。

运行测试：

```bash
python manage.py test
```

## 安全提示

当前设置包含开发环境配置，例如 `DEBUG = True` 和仓库中的固定 `SECRET_KEY`，不应直接用于公开部署。部署前请通过环境变量管理密钥、关闭调试模式、设置合适的 `ALLOWED_HOSTS`，并检查 Django 部署安全清单及 Redis、Memcached 的访问控制。

---

<a id="english"></a>

# English

An educational platform built with Django for learning and practicing course management, student enrollment, and real-time course chat.

> This is a personal learning project. The reference book is no longer known, so no unverified title or author is listed. The project uses Django 3.2 and requires Redis and Memcached for the configured services.

## Features

- Browse courses by subject and view course details
- Course owners manage courses, modules, and their ordering
- Course materials support text, video, images, and files
- Student registration, enrollment, and enrolled-course views
- Course chat using Django Channels and WebSockets
- Course API built with Django REST Framework
- Memcached caching and a Redis channel layer

## Tech stack

- Python and Django 3.2
- Django REST Framework
- Django Channels, WebSockets, and Redis
- SQLite (default database)
- Memcached
- HTML and CSS

## Project structure

```text
.
├── README.md
└── chatProject/
    └── mychat/
        ├── chat/       # Course chat
        ├── courses/    # Courses, modules, content, and API
        ├── students/   # Student registration, enrollment, and course pages
        ├── mychat/     # Django settings, URLs, and ASGI routing
        └── manage.py
```

## Run locally

Python, Redis, and Memcached are required. The default service addresses are Redis at `127.0.0.1:6379` and Memcached at `127.0.0.1:11211`. To change them, edit `chatProject/mychat/mychat/settings.py`.

```bash
cd chatProject/mychat
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

The repository does not include a dependency lock file. Install the main dependencies:

```bash
python -m pip install "Django==3.2.*" "channels[daphne]" channels-redis djangorestframework django-embed-video django-braces django-memcache-status pymemcache
```

Install additional packages if runtime errors report missing dependencies, and consider pinning verified versions in `requirements.txt`.

Initialize the database and create an administrator:

```bash
python manage.py migrate
python manage.py createsuperuser
```

Optionally load the subject fixture from `courses/fixtures/subjects.json`:

```bash
python manage.py loaddata subjects.json
```

Start Redis and Memcached, then run the development server:

```bash
python manage.py runserver
```

Open <http://127.0.0.1:8000/>. Django admin is available at <http://127.0.0.1:8000/admin/>.

Run tests with:

```bash
python manage.py test
```

## Security

The current settings include development configuration such as `DEBUG = True` and a hard-coded `SECRET_KEY`; do not use them for a public deployment. Load secrets from environment variables, disable debug mode, configure appropriate `ALLOWED_HOSTS`, review Django's deployment checklist, and restrict access to Redis and Memcached.
