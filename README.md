# IDgen_Su

[![AviUtl2 Catalog](https://a2cw.sevenc7c.com/badge/v/Suzuke.IDgen_Su)](https://a2cw.sevenc7c.com/package/Suzuke.IDgen_Su)

UUIDv4 や NanoID など 8 種類のユニーク ID をテキスト表示できる AviUtl2 用カスタムオブジェクトです。

## AI利用について

本ソフトウェアの一部または全部はAIによって作成されています。問題や改善については私の責任感に従い誠実な対応をするつもりですが、私の能力を超えて対応不能なケースが生じうることをご理解ください。

## 動作環境

- AviUtl2（`.obj2` 対応版）
- 追加のランタイムや外部ツールは不要

## インストール

### AviUtl2 カタログから（おすすめ）

AviUtl2 カタログで `IDgen_Su` を検索してインストールしてください。更新もカタログから行えます。

### 手動で入れる場合

1. [Releases](https://github.com/Suzukeh/IDgen_Su/releases) から `Suzuke.IDgen_Su.au2pkg.zip` をダウンロードし、AviUtl2 のプレビュー画面へドラッグ&ドロップします。
2. ファイルを手動配置する場合は、`@IDgen_Su.obj2` と `IDgen_Su.lua` の 2 ファイルを `data/Script/Suzuke.IDgen_Su/` へコピーしてください。

### アンインストール

AviUtl2 カタログからアンインストールするか、配置した `data/Script/Suzuke.IDgen_Su/` フォルダを削除してください。

## 使い方

1. タイムラインにカスタムオブジェクト `UUID`（`UUID@IDgen_Su`）を追加します。
2. **ID種別** で生成する ID の形式を選びます。
3. 別の ID を出したいときは **ｼｰﾄﾞ** を変えるか、**毎ﾌﾚｰﾑ更新** / **ｵﾌﾞｼﾞｪｸﾄ毎に変化** をオンにします。

## 対応 ID 一覧

| 種別 | 文字数 | 見た目 | 特徴 |
| --- | --- | --- | --- |
| UUIDv4 | 36文字 | `xxxxxxxx-xxxx-4xxx-rxxx-xxxxxxxxxxxx` | 16進数 + ハイフン、完全ランダム |
| NanoID | 21文字 | `V1StGXR8_Z5jdHi6B-myT` | URL-safe 短縮 ID、コンパクト |
| ULID | 26文字 | `01AN4Z07BY79KA1307SR9X4MV3` | タイムスタンプ内蔵、時系列ソート可能 |
| CUID | 25文字 | `ch72gsb320000udocl363eofy` | カウンター + 指紋付き、衝突耐性 |
| UUIDv7 | 36文字 | `xxxxxxxx-xxxx-7xxx-rxxx-xxxxxxxxxxxx` | UUID 形式で時系列ソート可能 |
| ShortID | 11文字 | `V1StGXR8_Z5` | YouTube 動画 ID 風、最短 |
| KSUID | 27文字 | `0o5Fs0EELR0fUjHjbCnEtdUwQe3` | base62、160bit 高エントロピー |
| Snowflake | 約16桁 | `5702808568918016` | 数字のみのコンパクト形式 |

## パラメータ

| 項目 | 範囲・選択肢 | 既定値 | 説明 |
| --- | --- | --- | --- |
| ID種別 | 上記 8 種 | UUIDv4 | 生成する ID の形式 |
| ｼｰﾄﾞ | 0 〜 100000 | 0 | 乱数の種。値を変えると別の ID になります |
| 毎ﾌﾚｰﾑ更新 | ON / OFF | OFF | ON にするとフレームごとに異なる ID を生成します |
| ｵﾌﾞｼﾞｪｸﾄ毎に変化 | ON / OFF | OFF | ON にすると複数配置したときオブジェクトごとに別の ID になります |
| ﾌｫﾝﾄ | フォント選択 | MS UI Gothic | 表示テキストのフォント |
| 文字ｻｲｽﾞ | 10 〜 200 | 30 | 表示テキストのサイズ |
| 文字色 | カラー選択 | 白（`0xffffff`） | 表示テキストの色 |
| 文字揃え | 9 方向 | 中央[中] | テキストの揃え位置 |

## 注意点

- **タイムスタンプ**: ULID / CUID / UUIDv7 / KSUID / Snowflake は本来 Unix 時間を使いますが、オブジェクトの再生時間を代用しています。外部ツールの時刻情報とは互換性がありません。
- **Snowflake**: 本来 64bit ですが、Lua の整数精度の制約により 52bit に短縮しています。
- **CUID のカウンター**: フレームを跨いで内部カウンターが増加します。`ｼｰﾄﾞ` や `ｵﾌﾞｼﾞｪｸﾄ毎に変化` を変更するとリセットされます。

## ライセンス

MIT License（Copyright (c) 2026 Suzuke）
