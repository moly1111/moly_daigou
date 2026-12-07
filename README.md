# Smart Warehouse Management & Visualization System (with RFID Integration)
### スマート倉庫管理・可視化システム（RFIDデータ連携対応）

> **Academic & Portfolio Notice / 大学院出願・研究関係者の皆様へ**
>
> - **Author / 開発者**: Keming Xing（幸 科銘 / コウ カメイ）— B.Eng. in Internet of Things Engineering, Guangdong Ocean University (Graduated June 2026)
> - **Relation to Undergraduate Thesis / 卒業研究との関係**:  
>   This repository contains the complete implementation of my undergraduate graduation thesis: **"Design and Implementation of Web-based Intelligent Warehouse Management and Visualization System"** (*Webベースのスマート倉庫管理・可視化システムの設計と実装*).  
>   To evaluate the system under realistic multi-SKU inventory and fulfillment constraints, it was modeled and deployed on an actual small-scale cross-border retail / proxy-purchasing (*daigou*) warehouse workflow (hence the repository name `moly_daigou`).
> - **Individual Contribution / 担当範囲**: **100% Solo Development（全モジュールを単独で設計・実装）** — including database modeling, Flask backend & authentication, **RFID inbound ingestion REST API (`POST /api/rfid/ingest`) & hardware simulator (`simulate_hardware/`)**, warehouse stock & turnover visualization dashboard, order fulfillment workflow, and Docker deployment.

---

## 🇯🇵 日本語概要（指導教員・入試関係者向け）

### 1. 本プロジェクトの概要と目的
中小規模の倉庫・在庫運用において、手作業による入出庫記録の遅延や在庫不整合を解消することを目的とし、**RFIDによる自動データ取得**と**Webベースの在庫管理・可視化**を一体化したシステムを単独で設計・実装しました。実運用シナリオ（多SKUの小規模越境小売・代購業務）を題材とすることで、実際の在庫変動・注文処理・発送作業を伴う現場データを収集・検証可能な構成としています。

### 2. 主な技術的実装（卒業研究のコア機能）
- **RFID入庫データ連携API（`blueprints/api_rfid`・`simulate_hardware/`）**：  
  `POST /api/rfid/ingest`（APIキー認証対応）を設計・実装し、RFIDリーダ／ハードウェア模擬スクリプトからの物品ID・SKU・数量データを受信してリアルタイムに在庫および入出庫履歴を自動更新します。
- **倉庫在庫・出庫トレンド可視化（管理ダッシュボード）**：  
  商品・SKUごとの在庫状況を一覧管理し、直近 1日／7日／30日間のアクセス・出荷頻度トップ10をグラフで可視化します。
- **注文・発送・バックエンド統合設計（`core/`・`blueprints/`・`services/`）**：  
  Flask + SQLAlchemy + SQLite を基盤に、多SKU在庫連動、部分発送・発送リスト自動集約、タイムアウト注文の自動キャンセル定期ジョブ、権限付きファイルアクセス制御を実装し、Docker Compose による再現可能な環境を構築しました。

### 3. 大学院研究への発展（Research Motivation）
本システムの実装と運用を通じて、**「在庫や入出庫履歴を記録・可視化するだけでは、倉庫内のロケーション配置や作業動線のボトルネックを自動改善できない」**という課題を実感しました。この経験が、RFID等の現場センシングデータを活用した**スマート倉庫のロケーション配置最適化・作業スケジューリング最適化**を大学院で研究する直接の動機となっています。

---

## 🇬🇧 English Summary

### Overview & Key Modules
- **RFID Ingestion Interface (`blueprints/api_rfid`, `simulate_hardware/`)**: Authenticated REST endpoint (`POST /api/rfid/ingest`) supporting item/SKU payload formats (`item_id;sku_id;qty` or logical SKU mapping) for hardware readers and simulation scripts.
- **Inventory & Turnover Visualization**: Real-time multi-SKU inventory tracking and 1/7/30-day Top-10 turnover bar charts to analyze item access frequency.
- **Full-Stack Operations & Deployment**: Built with **Python (Flask, SQLAlchemy, Flask-Migrate), Bootstrap 5, SQLite, Gunicorn, and Docker Compose**, featuring order/shipment aggregation, scheduled background jobs, and role-based access control.

### Repository Map (Core Modules)
```text
moly_daigou/
├── app.py / wsgi.py       # Application & Gunicorn entry points
├── core/                  # Database models, extensions, and utilities
├── blueprints/            # Modular routes: api_rfid, admin_bp, frontend, chat
├── simulate_hardware/     # RFID hardware ingestion simulator & documentation
├── services/              # Scheduled background jobs & notification services
├── templates/ & static/   # Jinja2 templates & visualization frontend
├── migrations/            # Alembic / Flask-Migrate database migrations
└── Dockerfile / docker-compose.yml  # Reproducible containerized deployment
```

### Quick Start (Docker)
```bash
git clone https://github.com/moly1111/moly_daigou.git
cd moly_daigou
cp .env.example .env   # Configure SECRET_KEY, ADMIN_USERNAME, ADMIN_PASSWORD, RFID_API_KEY
docker compose up -d --build
docker compose exec moly_daigou flask db upgrade
```
Access the web interface at `http://localhost:5000` and the warehouse management dashboard at `http://localhost:5000/admin`.

---

<details>
<summary><b>🇨🇳 中文详细文档（点击展开原版完整说明 / Click to expand full Chinese documentation）</b></summary>

## 功能概览

### 前台
- 商品浏览（多图、多规格、规格库存与价格联动）
- 注册/登录（邮箱验证码）、收货地址（多地址、默认地址）
- 购物车、下单、取消订单、付款截图上传
- 购物车结算时可选择收货地址
- 订单详情、发货通知（含快递号）
- 深浅主题、图片放大

### 后台
- 管理员登录（环境变量指定账号）
- **商品管理**：多图、规格（名称/展示价/购入价/库存/规格图）、置顶、删除
- **订单管理**：筛选、创建、标记收款、修改状态、导出发货清单
- **发货清单**：待发货按用户聚合，按订单逐条展示地址；支持勾选一个或多个商品项发货（部分发货）
- **用户管理**：创建用户、封禁/解封、编辑、删除；支持多地址维护（默认地址）
- **仓储可视化**：按商品/规格查看库存；**趋势**：近 1/7/30 天销量 Top 10 与柱状图
- **数据库**：只读查看所有表；验证密码后可双击单元格编辑数据
- 仪表盘、基础设置、版本管理

### 其他
- **聊天**：用户与管理员双向聊天（文字、图片、文件）；聊天附件鉴权访问
- **定时任务**：自动取消超时未付款订单、清理过期验证码
- **RFID 入库 API**：`POST /api/rfid/ingest`，支持「商品id;规格id;数量」或「商品id;L:逻辑规格编号;数量」，用于硬件/模拟入库

## 技术栈
Flask + SQLAlchemy + Flask-Login + Flask-Migrate + Bootstrap 5 + SQLite（默认）

## 环境变量
在项目根目录创建 `.env`（参考 `.env.example`）：
- 必填：`SECRET_KEY`、`ADMIN_USERNAME`、`ADMIN_PASSWORD`
- 可选：`DATABASE_URL`、`RFID_API_KEY`（配置后启用 RFID API 鉴权）、`SMTP_*`、`TIMEZONE` 等

</details>
