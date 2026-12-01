# educDjangoProject

一个用于学习和练习 Django 的教育平台项目。代码围绕在线课程、课程内容管理、学生选课，以及课程内实时聊天等功能展开。

> 这是个人学习项目，参考书名目前已无法确认，因此不在此标注未经核实的书名或作者。项目使用 Django 3.2；运行前请留意依赖版本及本地服务配置。

## 功能简介

- **课程浏览**：按主题浏览课程和课程详情。
- **课程管理**：课程创建者可以管理课程、模块及其顺序。
- **多种课程内容**：支持文本、视频、图片和文件内容。
- **学生功能**：注册账号、加入课程并查看已选课程。
- **实时聊天**：基于 Django Channels 和 WebSocket 的课程聊天室。
- **API**：课程应用包含 Django REST Framework API。
- **缓存**：配置了 Memcached 缓存，并使用 Redis 作为 Channels 的 channel layer。

## 技术栈

- Python
- Django 3.2
- Django REST Framework
- Django Channels / WebSocket
- SQLite（默认数据库）
- Redis（Channels）
- Memcached（缓存）
- HTML / CSS

## 项目结构

```text
.
├── README.md
└── chatProject/
    └── mychat/
        ├── chat/       # 课程聊天室
        ├── courses/    # 课程、模块和课程内容管理
        ├── students/   # 学生注册、选课和课程页面
        ├── mychat/     # Django 项目配置、URL 和 ASGI 配置
        └── manage.py
```

## 本地运行

### 1. 环境准备

需要 Python，以及本地运行的 Redis 和 Memcached。项目设置默认连接 `127.0.0.1:6379`（Redis）和 `127.0.0.1:11211`（Memcached）；如使用其他地址，请修改 `chatProject/mychat/mychat/settings.py`。

在仓库根目录执行：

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

安装项目使用的主要依赖：

```bash
python -m pip install "Django==3.2.*" "channels[daphne]" channels-redis djangorestframework django-embed-video django-braces django-memcache-status pymemcache
```

> 仓库目前没有提供依赖锁定文件。若安装或运行时提示缺少其他模块，请根据报错补装依赖，并考虑将确认后的依赖版本记录到 `requirements.txt`。

### 2. 初始化数据库

```bash
python manage.py migrate
```

可选：导入课程主题初始数据。项目中的数据文件位于 `courses/fixtures/subjects.json`：

```bash
python manage.py loaddata subjects.json
```

创建管理员账号：

```bash
python manage.py createsuperuser
```

### 3. 启动开发服务器

确认 Redis 和 Memcached 已启动后运行：

```bash
python manage.py runserver
```

在浏览器打开 <http://127.0.0.1:8000/>。Django 管理后台位于 <http://127.0.0.1:8000/admin/>。

## 测试

在 `chatProject/mychat` 目录下运行 Django 测试：

```bash
python manage.py test
```

## 安全提示

当前设置文件使用开发环境配置（包括 `DEBUG = True` 和仓库中定义的 `SECRET_KEY`），仅适合本地学习和测试。不要直接将这些配置用于公开部署；部署前应通过环境变量配置密钥、关闭调试模式、设置允许的主机，并按照 Django 部署清单检查安全设置。
