# セセノラ (Sesenola) Native Face Tracking アドオン（非公式）

VRChat の **Native Face Tracking（標準フェイストラッキング）** に対応させるための、**セセノラ（Sesenola）** 向け非公式アドオンです。

既存の表情シェイプキーを上書き・流用せず、専用の `FT_` シェイプキー（73 種）と **Modular Avatar** による非破壊セットアップ、部位ごとの強弱調整や ON/OFF ができる EX メニューをまとめて導入できます。

> **ご注意**  
> 本パッケージにはセセノラ本体の FBX・テクスチャ・マテリアル等のデータは一切含まれていません。あらかじめ BOOTH でセセノラ本体を購入・導入したプロジェクトでご使用ください。

---

## 事前に用意するもの（すべてリンク先から導入できます）

| 必要なもの | 推奨バージョン | 入手先・リンク |
| --- | --- | --- |
| **Unity** | `2022.3.22f1` | [VCC](https://vcc.docs.vrchat.com/) または [ALCOM](https://vrc-get.anatawa12.com/ja/alcom/) から導入 |
| **VRChat SDK - Avatars** | `3.10.6` 以上（動作確認：`3.10.7`） | VCC / ALCOM でプロジェクト作成時に導入 |
| **Modular Avatar**（NDMF 含む） | `1.20.0` 以上（動作確認：`1.20.1`） | [Modular Avatar 公式ページ](https://modular-avatar.nadena.dev/ja) |
| **BlendShare** (by Triturbo) | `1.0.3` 以上 | **[VCC / ALCOM 導入ページ（推奨）](https://tr1turbo.github.io/BlendShare/)** / [BOOTH](https://booth.pm/ja/items/5901276) |
| **セセノラ - Sesenola 本体** | 購入済みの本体パッケージ | [BOOTH（かなﾘぁさんち）](https://booth.pm/ja/items/8785252) |

※ **BlendShare は VCC / ALCOM（VPM）経由での導入を強くおすすめします。** BOOTH の `.unitypackage` 単体で入れると `com.autodesk.fbx` が入らず、FBX 生成ボタンが押せない場合があります。

---

## 導入手順（ステップ順）

### Step 1. 本アドオンをダウンロードする
1. このページの右側にある **[Releases](https://github.com/Mao-yakisugi/Sesenola_MA_NativeFT_v1.0/releases)** を開きます。
2. 最新リリースの **Assets** から `Sesenola_MA_NativeFT_v1.0.0.unitypackage` をダウンロードします。

### Step 2. プロジェクトの準備をする
1. VCC または ALCOM で、セセノラ用の Unity プロジェクトを開きます（導入前にプロジェクトのバックアップを取っておくと安心です）。
2. 上記の **VRChat SDK - Avatars (`3.10.6` 以上)**・**Modular Avatar (`1.20.0` 以上)**・**BlendShare (`1.0.3` 以上)**・**セセノラ本体** が入っていることを確認します。

### Step 3. パッケージをインポートする
1. ダウンロードした `Sesenola_MA_NativeFT_v1.0.0.unitypackage` を Unity の Project ウィンドウへドラッグ＆ドロップ（またはダブルクリック）してインポートします。
2. `Assets/Sesenola_MA_NativeFT_v1.0.0/` フォルダが作成されます。

### Step 4. BlendShare でフェイストラッキング用 FBX を生成する
1. Unity の Project ウィンドウで `Assets/Sesenola_MA_NativeFT_v1.0.0/BlendShare/Sesenola_FT_BlendShapes.asset` をクリックして選択します。
2. Inspector 上で、元のアバター FBX に `Assets/Sesenola/FBX/Sesenola.fbx` が入っていることを確認します。
3. Inspector の **「新しい FBX としてシェイプキーを適用（Apply BlendShapes as new FBX）」** ボタンをクリックします。
   - 元の `Sesenola.fbx` を直接上書きせず、73 種の `FT_` シェイプキーが追加された新しい FBX が出力されます。
   - ※ 既に別アドオン等で `Body` に BlendShare を適用している場合は、BlendShare の **「アドバンスドシェイプキー生成ツール」** を使って複数の差分をまとめて適用してください。

### Step 5. アバターの Body メッシュを差し替えて Prefab を置く
1. シーン（Hierarchy）に配置したセセノラの配下にある **`Body`** を選択します。
2. Inspector の **Skinned Mesh Renderer** → **Mesh** に、Step 4 で生成した新しい FBX の中の **`Body`** をドラッグ＆ドロップして差し替えます。
3. `Assets/Sesenola_MA_NativeFT_v1.0.0/Sesenola_NativeFT.prefab` を、シーン上の **セセノラのルート（直下）** へドラッグ＆ドロップして配置します。

### Step 6. アップロードして確認する
1. 通常どおり **VRChat SDK** のコントロールパネルからビルド＆アップロードします。
   - Modular Avatar がビルド時に自動で Native Face Tracking 設定・FX レイヤー・EX メニューを統合します。
2. VRChat 内で Expression Menu を開き、**`Face Tracking`** メニューが増えていれば導入完了です！

---

## EX メニュー構成

追加される消費パラメーターは **20 bit**（同期あり・設定保存あり）です。  
メニュー名：**`Face Tracking`**

| 項目名 | 種別 | 機能 |
| --- | --- | --- |
| **FT ON/OFF** | Toggle | フェイストラッキング全体の ON/OFF（OFF でも音声リップシンクは動作します） |
| **顔 強弱 (目・眉)** | Radial Puppet | 目・眉トラッキングの強さ調整（0〜100%） |
| **口 強弱 (口・頬)** | Radial Puppet | 口・頬・顎・鼻トラッキングの強さ調整（0〜100%） |
| **舌トラッキング** | Toggle | 舌（TongueOut＋10 種）の ON/OFF |
| **瞬き検知** | Toggle | 瞬き（EyeClosed）の ON/OFF |
| **瞳孔トラッキング** | Toggle | 瞳孔の拡大・縮小の ON/OFF（縮小は誤反応軽減のため 0.85 倍に調整済み） |

---

## よくあるトラブルと対処

- **BlendShare の「新しい FBX としてシェイプキーを適用」ボタンが押せない**  
  `com.autodesk.fbx` パッケージが不足している状態です。[BlendShare の VCC / ALCOM 導入ページ](https://tr1turbo.github.io/BlendShare/) から VPM 経由で入れ直してください。
- **アップロード時に「Read/Write」関連のエラーが出る**  
  通常は元の `Sesenola.fbx` から自動引き継ぎされますが、万一エラーが出た場合は Step 4 で生成した FBX を選択し、Inspector の **Model** タブにある **Read/Write** にチェックを入れて **Apply** を押してください。
- **Modular Avatar のメニューやコンポーネントでエラーが出る**  
  Modular Avatar が `1.20.0` 未満だと Native Face Tracking コンポーネントに対応していません。ALCOM / VCC で `1.20.0` 以上にアップデートしてください。

---

## ライセンス・改変・再配布について

- **本アドオンの改変・再配布は自由です**（クレジット表記は任意）。  
  元のアバター作者様・使用ツール作者様など、他の権利者の権利や利用規約を侵害しない範囲でご自由にご利用・改変・再配布いただけます。
- ただし、**セセノラ本体の FBX・テクスチャ・マテリアル等を含んだ状態での再配布は禁止**です（元アバターの VN3 ライセンスに従ってください）。
- 本アドオンは非公式・無保証です。自己責任でのご利用をお願いいたします（導入前のバックアップ推奨）。
- 作成・調整には AI を補助的に利用しています。
- シェイプキー差分の抽出・適用には **BlendShare by Triturbo**（MIT License）を使用しています。
