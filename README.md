# lunch-recommendation

[![CI](https://github.com/wongi-jeong/lunch-recommendation-web-service/actions/workflows/ci.yml/badge.svg)](https://github.com/wongi-jeong/lunch-recommendation-web-service/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

現在地と好みをもとに、昼食の店を提案するWebアプリケーションです。提案された店をルーレットや投票にかけて、同僚と一緒にその日の店を決められます。

| 項目 | 内容 |
|---|---|
| 期間 | 2025年11月〜2026年3月 |
| チーム | 4名（開発2名、デザイン2名） |
| 自分の担当 | 開発の主担当。バックエンドの提案ロジックと外部API連携、DB設計、フロントエンドの大部分 |

한국어: [README.ko.md](README.ko.md)

![メイン画面と周辺の店の提案](docs/demo-main.png)

## 見てほしいところ

時間のない方は、次の3か所をご覧ください。

| 場所 | 内容 |
|---|---|
| [RestaurantService.java](backend/src/main/java/kr/io/diduga/lunch_recommendation/service/RestaurantService.java) | Google Places APIの呼び出しと提案ロジック。APIキーがないときにサンプルデータへ切り替える処理 |
| [VoteService.java](backend/src/main/java/kr/io/diduga/lunch_recommendation/service/VoteService.java) | ログインしていない人も参加できる投票と、二重投票の防止 |
| 下の「調査から機能へ」 | 47名のアンケート結果をどの機能に結びつけたかの記録 |

## 開発の背景

会社員にとって、毎日の昼食の店選びは小さな負担です。一人で決めるときも、同僚と決めるときも、候補を出して絞るまでに時間がかかります。この手間を減らすために、候補を出すところから決めるところまでを一つのサービスにまとめました。

## 調査から機能へ

実装の前にアンケートを行い、その結果から作る機能と作らない機能を決めました。アンケートはGoogleフォームで実施し、47名から回答を得ています。

| 調査でわかったこと | 作った機能 |
|---|---|
| 昼食の決め方は「同僚と相談」が64% | チーム投票（多数決） |
| 「近くの行きつけの店」が36% | お気に入り |
| 「その場で決める」が32% | ランダム提案、ルーレット |
| 約60%が会社の近くで昼食をとる | 現在地からの距離での絞り込み |

優先度が低いと判断したものは、範囲から外しました。価格帯での絞り込みと好みに合わせた提案は企画とデザインまで、待ち時間や予約は対象外です。

調査の流れは、課題定義、アンケート、ペルソナ、ニーズの優先順位づけ、情報設計（IA）の順です。企画と調査はチーム全員で行いました。

| 情報設計（IA） | ペルソナ | アンケート結果 | ニーズの優先順位 |
|---|---|---|---|
| ![IA](docs/research-ia.png) | ![ペルソナ](docs/research-persona.png) | ![アンケート](docs/research-survey.png) | ![ニーズ](docs/research-needs.png) |

## 主な機能

| 機能 | 内容 |
|---|---|
| 周辺の店の提案 | 現在地の周辺から、選んだ料理の種類に合う店を提案 |
| 絞り込み | 料理の種類、営業中のみ、距離。よく使う条件は保存可能 |
| ルーレット | 提案された店から1店を選び、結果を共有 |
| 投票 | 投票の作成、共有、終了。結果は地図に表示し、終了を通知 |
| お気に入り | よく行く店を保存 |
| 会員機能 | 会員登録、ログイン、マイページ、退会 |

![ルーレットとチーム投票](docs/demo-vote.png)

## 工夫した点

### 外部APIの呼び出しを減らす

Google Places APIとDistance Matrix APIは、呼び出すたびに料金がかかります。そこで次の3点を実装しました。

- 料理の種類をGoogle側の店舗タイプに対応づけ、APIの段階で絞り込む
- フィールドマスクで、画面に使う項目だけを取得
- 徒歩距離の計算は、絞り込みが済んだ店だけを対象に実行

### 距離が取得できない不具合の原因を特定

距離の計算で、結果が0件になることがありました。原因は、出発地を座標で、目的地をPlace IDで指定していたことです。両方を座標にそろえて解消しました。

### APIキーがなくても動かせる

このリポジトリを見た人がすぐ試せるように、デモモードを用意しました。APIキーが未設定のときは、サーバーがサンプルデータを返します。Dockerのコマンド1つで、データベースを含む全体が起動します。

### ログインなしの投票で二重投票を防ぐ

投票はURLを共有して参加してもらうため、ログインを必須にできません。そこで、会員ID、ブラウザに保存した匿名ID、端末の特徴から作ったハッシュ値の3つを照合し、同じ人の2回目の投票を拒否しています。

### デザインから実装への受け渡し

デザイナー2名がFigmaで作ったコンポーネントを、Figma Dev Mode MCPを使ってVueのコードに反映しました。デザインファイルは[こちら](https://www.figma.com/design/E64gTfIyewiOjxKSIDBCWk/Diduga_Design?node-id=0-1)です。

## 使用技術

| 領域 | 技術 |
|---|---|
| バックエンド | Java 25, Spring Boot 3.5, Spring Security, Spring Data JPA |
| フロントエンド | Vue 3, Vue Router, Vite 7 |
| データベース | MySQL 8 |
| 外部API | Google Places API (New), Distance Matrix API, Maps JavaScript API |
| 実行環境とCI | Docker Compose, GitHub Actions |

## 構成

```
[Vue 3 / Vite]  --(/api)-->  [Spring Boot REST]  -->  [MySQL]
      |                              |
 Maps JavaScript API          Places API / Distance Matrix API
```

地図の表示はブラウザから、店の検索と距離の計算はバックエンドからGoogleのAPIを呼び出します。ブラウザ用のキーとサーバー用のキーは分けています。

## チーム

| 名前 | 担当 | 内容 |
|---|---|---|
| Wongi Jeong ([@wongi-jeong](https://github.com/wongi-jeong)) | 開発（主担当） | バックエンドの提案ロジックとGoogle Places連携、飲食店・会員・投票のドメインとDBの設計、フロントエンドの大部分 |
| Heesun Hong ([@h3136514](https://github.com/h3136514)) | 開発 | プロジェクトの初期構築、リポジトリ管理 |
| Kim Juhui | デザイン | Figmaでのデザインシステム、画面、コンポーネントの設計 |
| Jang Yujin | デザイン | Figmaでのデザインシステム、画面、コンポーネントの設計 |

開発の担当範囲は、コミット履歴でも確認できます。

## 動かし方

Dockerがあれば、次のコマンドで起動します。MySQL、JDK、Node.jsのインストールは不要です。

```bash
docker compose up --build
```

起動したら、ブラウザで http://localhost:5173 を開きます。料理の種類を選んでボタンを押すと、サンプルの店が提案されます。デモモードでは地図だけが表示されません。

<details>
<summary>実際の店舗データと地図を使う</summary>

[Google Cloud Console](https://console.cloud.google.com)でキーを2つ発行します。

| キー | 有効にするAPI | 設定する変数 |
|---|---|---|
| サーバー用 | Places API (New) | `GOOGLE_MAPS_API_KEY` |
| ブラウザ用 | Maps JavaScript API | `VITE_GOOGLE_MAPS_API_KEY` |

ルートの`.env`に入れて、ビルドし直します。

```bash
cp .env.example .env
docker compose up --build
```

ブラウザ用のキーは外から見えるため、HTTPリファラー制限を設定してください。`.env`と`application.properties`は`.gitignore`の対象です。

</details>

<details>
<summary>Dockerを使わずに起動する</summary>

JDK 25、Node.js 22.12以上、MySQL 8以上が必要です。

```sql
CREATE DATABASE lunch_recommendation;
```

```bash
cd backend
cp src/main/resources/application.properties.example src/main/resources/application.properties
# application.properties にDBの接続情報を入力
./gradlew bootRun          # http://localhost:8080
```

```bash
cd frontend
cp .env.example .env
npm install
npm run dev                # http://localhost:5173
```

</details>

## 今後の課題

- 自動テストの追加。現在のCIはビルドの確認までで、APIのテストは未整備
- 価格帯での絞り込みと、好みに合わせた提案の実装
