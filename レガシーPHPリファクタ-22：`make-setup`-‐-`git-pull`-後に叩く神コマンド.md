Webアプリケーションの開発で、チームメンバーが `git pull` した直後にこんなトラブルが起きることはありませんか？

### パターン1：Composer のパッケージ追加

* **従来の流れ**
   1. 担当者：Composer に新パッケージを入れて新機能をリリース（メンバーへの事前案内なし）
   2. メンバーA：`git pull` してアクセスした瞬間、画面が真っ白に。「さっきまで表示できていたのに、トップページを表示できません…（助けを求める）」
   3. 担当者：「あ、`composer install` 実行しました？」

* **Makefile を導入した世界**
   * メンバーA：いつものように `git pull` して `make setup` を叩くだけ
   * **結果**：Make が `composer.lock` の変更を検知し、自動かつ確実に依存関係を同期。エラーを踏む隙を与えずに最新環境が手に入る。



### パターン2：Docker 構成（PHPバージョン等）の変更

* **従来の流れ**
   1. 担当者：「PHPのバージョンを上げました！手順書にしたがって `docker compose build` してください」
   2. メンバーA：「手順通りやったはずなのにエラーで表示できないです…（助けを求める）」
   3. 担当者：「`docker compose logs -f` に何が表示されてますか…」

* **Makefile を導入した世界**
   * メンバーA：いつものように `git pull` して `make setup` を叩くだけ
   * **結果**：Make が `docker-compose.yml` や `Dockerfile` のタイムスタンプ変更を検知し、自動かつ確実に `--pull` 付きでリビルドを実行。エラーを踏む隙を与えずに最新環境が手に入る。


こうした「手順の伝え忘れ」や「手順漏れによる環境差異のエラー」対応に割く時間は、地味なストレスです。

これを解決するのが、Makefile の出番です。

---

## 全実行型のセットアップ

まず思いつくのは、必要なタスクを並べる全実行型のセットアップです。

```makefile
setup:
	# .env.example と .env の比較やコピー
	docker compose build --pull
	$(MAKE) composer-install
	pnpm install --frozen-lockfile
```

この構成には大きなジレンマがあります。
Dockerfile や docker-compose.yml の構成によっては、docker compose build --pull にはそれなりの時間がかかります。
git clone 後の初回セットアップ専用としてはいいのですが、日常の git pull のたびに毎回実行するには重すぎます。

この重い処理を避けつつ、日常の git pull 後でも気兼ねなく叩けるようにするにはどうすればいいのか？

---

## 状態管理ファイル（`.make/`）を活用した Makefile（決定版）

Makefile 本来の機能である「ファイルのタイムスタンプ比較と依存関係の解決」を活用したバージョンがこちらです。

実際にすべての面倒な同期を自動化する `Makefile` がこちらです。あらかじめ `.gitignore` に `.make/` を追加しておきます。

```makefile
# 📁 setup用の状態管理ファイルの保存先ディレクトリ
STATE_DIR := .make

# git clone 直後や日常の git pull後に実行してください
# @note GitHub Actions ワークフロー (.github/workflows/feature.yml) のセットアップ手順と同期しています。
.PHONY: setup
setup: .env $(STATE_DIR)/.docker-compose-build $(STATE_DIR)/.composer-installed $(STATE_DIR)/.pnpm-installed
	@printf '\n=== Docker コンテナの起動確認 ===\n'
	docker compose up -d --remove-orphans
	docker compose run --rm php-web bash scripts/chmod.sh

	@printf '\n🎉 セットアップが完了しました！\n'

# ディレクトリが存在しない場合は自動で作成する
$(STATE_DIR):
	@mkdir -p $(STATE_DIR)

.env: .env.example
	@echo "=== .env の差分チェック ==="
	@if [ ! -f .env ]; then \
		cp .env.example .env && \
		echo "Created .env from .env.example"; \
	else \
		MISSING=$$(grep -v '^#' .env.example | grep '=' | cut -d'=' -f1 | while read -r key; do \
			if ! grep -q "^$${key}=" .env; then \
				echo "  - $${key}"; \
			fi; \
		done); \
		if [ -n "$${MISSING}" ]; then \
			echo "⚠️  .env.example に新しい変数が追加されています。"; \
			printf '以下の変数を .env に追加してください:\n\n'; \
			printf '%s\n\n' "$${MISSING}"; \
		else \
			echo "✅ .env は最新です。"; \
		fi; \
	fi

# Docker コンテナのビルド（$(STATE_DIR) ディレクトリ自体の存在も依存関係に加える）
DOCKER_FILES := $(shell find docker -type f)
$(STATE_DIR)/.docker-compose-build: docker-compose.yml $(DOCKER_FILES) | $(STATE_DIR)
	@printf '\n=== Docker コンテナのビルド ===\n'
	docker compose build --pull
	@touch $@

# Composer のインストール（Composer はDocker経由で実行します）
$(STATE_DIR)/.composer-installed: composer.json composer.lock $(STATE_DIR)/.docker-compose-build | $(STATE_DIR)
	@printf '\n=== Composer パッケージの同期 ===\n'
	$(MAKE) composer-install
	@touch $@

# pnpm のインストール（pnpm はホストOSで実行します）
$(STATE_DIR)/.pnpm-installed: package.json pnpm-lock.yaml | $(STATE_DIR)
	@printf '\n=== pnpm パッケージの同期 ===\n'
	pnpm install --frozen-lockfile
	@touch $@

```

---

## 設計のこだわり・解説ポイント

この Makefile のミソは、**実体のないタスクに「空ファイル（センチネルファイル）」を紐付けてタイムスタンプを管理している点**にあります。

### 1. `.make/` ディレクトリによる状態管理

例えば、`docker compose build` や `composer install` は特定の単一ファイルを生成するわけではありません。そこで、処理が成功した最後に `touch $@` を実行し、`.make/.composer-installed` といったタイムスタンプ記録用の空ファイルを作成します。

* 依存元（例: `composer.lock`）が更新される
* 依存元の更新日時が `.make/.composer-installed` より新しくなる
* Make がそれを検知して自動的に Composer の同期処理を再実行する

この仕組みのおかげで、何も変更がない時はそれぞれの処理が**一瞬でスキップ**され、変更があった時だけピンポイントで自動実行されます。

### 2. `.env.example` の親切な差分検出

`.env` が存在しない場合は `.env.example` からコピーしますが、すでに存在する場合は「`.env.example` にあって、自分の `.env` にまだない変数名」だけを shell スクリプトで抽出して警告を出してくれます。
上書きして個人の設定値を消してしまう危険を避けつつ、追記すべき環境変数を明確に教えてくれます。

### 3. オーダーディペンデンシー（`| $(STATE_DIR)`）の活用

`| $(STATE_DIR)` という記法は、Make の「オーダーディペンデンシー（Order-only Prerequisites）」と呼ばれる機能です。
ディレクトリ自体のタイムスタンプ更新によって無駄な再ビルドが走るのを防ぎつつ、「ディレクトリが存在しなければ作成する」という依存関係だけを安全に定義しています。

---

## 導入して実感したメリット

1. **Slackでの「手順書アナウンス & エラー問い合わせ」がなくなる**
「PHPバージョン変えました」「新パッケージ追加しました」というアナウンスも、それを見たメンバーが手順を忘れてハマることもなくなります。
2. **`git pull` 後の心理的ハードルが下がる**
「何か変わったかな？」と個別にコマンドを調べる必要がなく、とりあえず `make setup` を叩けば勝手に最短ルートで環境が最新化されます。
3. **新メンバーのオンボーディングが爆速になる**
`git clone` した後に「`make setup` してね」の一言ですべてのセットアップが完結します。

---

## まとめ

当初は、重い処理を上から並べただけの「全実行型のセットアップ」を考えていました。しかし、それだと `git pull` のたびに毎回重いビルドが走ってしまうし。

そこで「毎回重くならないようにしたい」とAIに相談したところ、このタイムスタンプ（状態管理ファイル）を用いた差分実行方式を提案してくれました。
ただ、最初はAIがプロジェクトルートに 状態管理ファイル `.docker-compose-build` などをバシバシ生成してきました。「いやいや、`.make/` の中にまとめてよ」などと壁打ち・調整を重ねて、いまの形に落ち着きました。

日常の `git pull` のたびに叩くだけでいい感じに環境を整えてくれるこの `make setup` は、**神コマンド** だと思います！


## 参考コード

- https://github.com/ninton/smartybook/blob/main/Makefile
