# pubmed-summarizer

PubMed の論文 URL を貼るだけで複数論文のアブストラクトを **NCBI E-utilities API** から自動取得し、「介入・対象・主要アウトカム・限界」の 4 軸で構造化要約する **Claude Code 用 Skill** です。

リハビリ・治療系の専門職（理学療法士・作業療法士・柔道整復師・鍼灸師など）の論文サーベイを想定して設計されています。

---

## できること

PubMed URL を複数貼り付けるだけで、以下を自動生成します。

- 4 軸（介入 / 対象 / 主要アウトカム / 限界）の比較表
- 出典リスト（PMID 付き）
- 臨床への示唆 3 行サマリ
- 不足情報・追加サーベイ提案（PubMed クエリ形式）

### 入力例

```
以下の論文を比較表にしてください。

https://pubmed.ncbi.nlm.nih.gov/26774869/
https://pubmed.ncbi.nlm.nih.gov/21803529/
https://pubmed.ncbi.nlm.nih.gov/28723758/
```

Skill が裏で以下を実行してアブストラクトを取得します。

```bash
curl -s 'https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=26774869,21803529,28723758&rettype=abstract&retmode=text'
```

---

## ⚠️ 動作環境

**Claude Code 専用です。** claude.ai（Web / Desktop の Projects・Skills）では動作しません。

| 環境 | 動作 | 理由 |
|------|------|------|
| **Claude Code** | ✅ URL 貼り付けだけで動く | Bash で `curl` を直接叩けるため |
| claude.ai (Web / Desktop) | ❌ URL 自動取得は不可（アブスト手動貼り付けなら可） | `eutils.ncbi.nlm.nih.gov` がドメイン許可外のため |

Claude Pro ($20/月) 加入者は Claude Code を追加課金なしで使えます（5 時間で 45 メッセージ程度の制限あり）。

---

## インストール

### 方法 A: グローバル Skill として配置（推奨）

```bash
# Skill ディレクトリにクローン
git clone https://github.com/nyagato-00/pubmed-summarizer.git ~/.claude/skills/pubmed-summarizer
```

Claude Code がローカル Skill として自動認識します。

### 方法 B: 都度添付

`SKILL.md` をダウンロードして、Claude Code のチャットに添付しても動きます。

---

## 使い方

### パターン A: URL を貼る（推奨）

PubMed の検索結果から論文の URL を複数コピーして貼り付けるだけです。

1. PubMed で目的のキーワード検索（例: `knee osteoarthritis exercise therapy`）
2. 興味のある論文ページを開いて URL をコピー
3. Claude Code に貼り付け（改行区切りで OK）

取得状況は出力冒頭で必ず報告されます（取得成功 / 失敗、重複 PMID の除外結果など）。

### パターン B: アブストラクト直接貼り付け

E-utilities が落ちている時、または論文を 1 本ずつ詳細に渡したい時に使えます。各論文の Abstract セクションを貼り付けてください。

### パターン C: PDF 添付

Claude Code は PDF を添付できます。フルテキスト PDF を 1〜数本添付して「比較表にして」と頼めば動きます（画像ベースの PDF は OCR されないので注意）。

---

## 応用テクニック

### 日本語訳付き

```
比較表と臨床への示唆に加えて、各論文の Conclusion を日本語訳もつけてください
```

専門用語は英語併記されるので、読みやすく信頼性も保てます。

### 評価軸の追加

```
標準の 4 軸に加えて、「コスト効率」「セッション数」も列に入れてください
```

論文に該当情報がなければ `論文に記載なし` と明記されます。

### エビデンスレベル判定

```
各論文のエビデンスレベル（I〜V）も判定してください
```

研究デザインに基づいて階層化されます。

---

## うまく動かない時

| 症状 | 対処 |
|------|------|
| 「`eutils.ncbi.nlm.nih.gov` が許可ドメイン外」エラー | claude.ai で動かしている可能性。Claude Code に切り替える |
| `curl` が見つからない | Claude Code に Bash ツール権限を許可しているか確認 |
| 一部 PMID だけ取得失敗 | 失敗した PMID を Skill が冒頭で報告するので、その論文のみアブストラクトを追加で貼る |
| 「reCAPTCHA でブロック」エラー | Skill が誤って `pubmed.ncbi.nlm.nih.gov` 本体を叩いている。「`eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi` を使って」と明示的に指示 |
| 論文に書かれていない数字が出てくる | 「論文に書かれていない情報は『論文に記載なし』と書いてください」と再指示 |
| 表が崩れる | 「Markdown のテーブル形式で出力して」と指定 |
| 結論が断定的すぎる | 「『示唆されている』『報告されている』レベルの表現に修正してください」 |

---

## 注意事項（必読）

- **AI の要約は補助** です。論文の最終的な解釈・批判的吟味は必ず人間が行ってください
- **エビデンスレベルが低い研究** を高エビデンスのように扱わないよう注意（症例報告と RCT は別物）
- **臨床応用の判断** は所属施設のプロトコル、患者個別状況、最新ガイドラインと合わせて行ってください
- **論文の著作権** に配慮し、要約を商用配布する場合は引用ルールを確認してください
- **NCBI E-utilities の利用ガイドライン**: 1 秒間に 3 リクエスト以上送らない、大量取得は 1 リクエストにまとめる。詳細は [NCBI 公式ドキュメント](https://www.ncbi.nlm.nih.gov/books/NBK25497/) を参照

---

## ライセンス

MIT License — 詳細は [LICENSE](./LICENSE) を参照。

---

## クレジット

この Skill は **セラピストドットコム セミナー「プロのエンジニアが本気で使う Claude」（2026/5/26）** の配布物として作成されました。
