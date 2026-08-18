---
sidebar_position: 5
displayed_sidebar: docs
description: "Beekeeper Studio は StarRocks をネイティブサポートする、オープンソースでクロスプラットフォームの SQL エディタおよびデータベース管理ツールです。"
---

# Beekeeper Studio

Beekeeper Studio は、Windows、macOS、Linux に対応した、オープンソースでクロスプラットフォームの SQL エディタおよびデータベース管理ツールです。バージョン 6.0 以降、Beekeeper Studio にはネイティブの StarRocks ドライバーが搭載されており、他のサポート対象データベースと同じようにスキーマの参照やクエリの実行が StarRocks に対して行えます。

## 前提条件

Beekeeper Studio 6.0 以降がインストールされていることを確認してください。

Beekeeper Studio は [https://www.beekeeperstudio.io/get](https://www.beekeeperstudio.io/get) からダウンロードできます。

## インテグレーション

StarRocks に接続するには、以下の手順に従ってください：

1. Beekeeper Studio を起動します。

2. 接続画面の **Connection Type** ドロップダウンリストから **StarRocks** を選択します。

   ![Beekeeper Studio - 接続画面](../../_assets/IDE_beekeeper_1.png)

3. 以下の接続設定を構成します：

   - **Host**：StarRocks クラスターの FE ホスト IP アドレス。
   - **Port**：StarRocks クラスターの FE クエリポート。例：`9030`。
   - **User**：StarRocks クラスターへのログインに使用するユーザー名。例：`admin`。
   - **Password**：StarRocks クラスターへのログインに使用するパスワード。
   - **Default Database**：（オプション）接続後にデフォルトで使用するデータベース。

4. **Test** をクリックして接続設定の正確さを確認し、**Connect** をクリックします。**Save Connection** で接続に名前を付けて保存しておくと、後で再利用できます。

5. 接続が確立されると、左側のサイドバーでデータベースとテーブルを参照し、SQL エディタでクエリを作成・実行できます。

   ![Beekeeper Studio - SQL エディタ](../../_assets/IDE_beekeeper_2.png)
