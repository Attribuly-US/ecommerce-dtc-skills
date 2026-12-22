[English](./README.md) | [简体中文](./README.zh-CN.md) | **日本語**

# Attribuly ECマーケティング分析スキル

[Attribuly](https://attribuly.com/) のアトリビューションデータを使って、Shopify と WooCommerce ストアのマーケティング成果を分析する、オープンソースの AI スキル集です。Claude Code、Codex、Cursor、ChatGPT、OpenClaw で利用でき、週次レポートの作成、ROAS が変動した原因の調査、予算配分の検討に役立ちます。

Attribuly は、Shopify ブランド向けの訪問者識別・カゴ落ち回収プラットフォームで、マーケティングアトリビューション機能も備えています。このリポジトリは、そのうちアトリビューションを扱います。

![AI エージェントが週次マーケティングレポートを作成する様子](assets/weekly-report-workflow.gif)

## できること

| 質問 | スキル |
| :--- | :--- |
| 先週の成果はどうだった？ | [`weekly-marketing-performance`](references/weekly-marketing-performance.md) |
| 今日の数値に異常はある？ | [`daily-marketing-pulse`](references/daily-marketing-pulse.md) |
| Google 広告の ROAS が下がったのはなぜ？ | [`google-ads-performance`](references/google-ads-performance.md) |
| 成果が出ている Meta キャンペーンはどれ？ | [`meta-ads-performance`](references/meta-ads-performance.md) |
| Meta と Shopify の数値が合わないのはなぜ？ | [`attribution-discrepancy`](references/attribution-discrepancy.md) |
| 予算をどこに移すべき？ | [`budget-optimization`](references/budget-optimization.md) |
| オーディエンスは重複している？ | [`audience-optimization`](references/audience-optimization.md) |
| tCPA や tROAS の目標値は適切？ | [`bid-strategy-optimization`](references/bid-strategy-optimization.md) |
| ユーザーはどこで離脱している？ | [`funnel-analysis`](references/funnel-analysis.md) |
| 問題は LP？それとも流入の質？ | [`landing-page-analysis`](references/landing-page-analysis.md) |
| 差し替えるべき Google のクリエイティブは？ | [`google-creative-analysis`](references/google-creative-analysis.md) |
| Meta 広告のクリエイティブは疲弊している？ | [`meta-creative-analysis`](references/meta-creative-analysis.md) |

## 出力例

> 実在するストアのものではない、架空のデータです。形式はエージェントやモデルによって異なります。

**質問：** `先週の成果はどうだった？`

| チャネル | 広告費 | アトリビューション売上 | ROAS | 前週の ROAS | 新規顧客 ROAS |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Google 広告 | $4,000 | $14,000 | 3.50 | 3.45 | 1.20 |
| Meta 広告 | $6,000 | $12,000 | 2.00 | 2.70 | 1.40 |
| **合計** | **$10,000** | **$26,000** | **2.60** | **3.00** | **1.32** |

**分析結果：** 広告費は横ばいで、全体の ROAS は 13% 低下しました。低下の要因は Meta で、Google はほぼ安定しています。

**次のステップ：** 予算を動かす前に、Meta のクリック率とコンバージョン率をキャンペーン別に確認してください。ROAS は Google のほうが高いものの、広告費 1 ドルあたりの新規顧客売上は Meta のほうが上回っています。

## 必要なもの

- Attribuly の **Enterprise** プラン、またはその 7 日間無料トライアル（どちらも API と MCP を利用できます）
- Attribuly に接続済みの Shopify または WooCommerce ストア
- Attribuly の API キー（**Settings → API Keys** で取得）
- ファイルの読み取りと API リクエストができる AI エージェント

スキル自体は Apache 2.0 ライセンスで無料ですが、利用する Attribuly API は Enterprise プラン限定です。まずは [7 日間の Enterprise トライアル](https://attribuly.com/pricing/)でお試しいただけます。

**データについて質問するだけなら、** [Attribuly MCP サーバー](https://attribuly.com/product/mcp/)が便利です。OAuth で ChatGPT、Codex、Claude に接続でき、API キーは不要です（こちらも Enterprise が必要です）。分析手順や判断ルールも使いたい場合は、このリポジトリをご利用ください。

## クイックスタート

### Claude Code、Codex、Cursor などのエージェント

1. リポジトリをクローンします。

   ```bash
   git clone https://github.com/Attribuly-US/ecommerce-dtc-skills.git
   cd ecommerce-dtc-skills
   ```

2. API キーを環境変数に設定します。チャットに貼り付けたり、コミットしたりしないでください。

   ```bash
   export ATTRIBULY_API_KEY="your_api_key"
   ```

   Windows PowerShell の場合：

   ```powershell
   $env:ATTRIBULY_API_KEY = "your_api_key"
   ```

3. このフォルダーでエージェントを起動し、次のように入力します。

   ```text
   SKILL.md を読み込んで、私のストアの週次マーケティングレポートを作成してください。
   ```

<details>
<summary><strong>ChatGPT（カスタム GPT）</strong></summary>

1. `references/` 内の Markdown ファイルを Knowledge としてアップロードします。
2. `SKILL.md` の内容を GPT の Instructions に追加します。文字数の上限を超える場合は、`SKILL.md` も Knowledge としてアップロードし、その内容に従うよう GPT に指示します。
3. `references/` に記載された Attribuly API のエンドポイントを使って Action を作成し、API キーを Action の認証設定に保存します。

この GPT は非公開にしてください。利用できる人は誰でも、ストアのデータを照会できる可能性があります。

</details>

<details>
<summary><strong>OpenClaw</strong></summary>

1. [ClawHub](https://clawhub.ai/alexchulee/skills/attribuly) からスキルをインストールします。
2. API キーを設定し、ゲートウェイを再起動します。

   ```bash
   openclaw config set skills.entries.attribuly-dtc-analyst.env.ATTRIBULY_API_KEY "your_api_key"
   openclaw gateway restart
   ```

</details>

自分で環境を用意したくない場合は、Attribuly がホストする [AllyClaw](https://attribuly.com/product/allyclaw/) もあります。現在はウェイティングリストへの登録が必要です。

## 仕組み

1. エージェントが `SKILL.md` を読み、質問に合ったスキルを選びます。
2. 必要な指標を Attribuly API から取得します。
3. スキルの参照ファイルにある確認項目と判断ルールに沿って分析します。
4. 分析結果と提案を提示します。内容はご自身で確認してください。

必要に応じて、[MySQL](data-sources/mysql-database-connector.md) と [ClickHouse](data-sources/clickhouse-database-connector.md) に読み取り専用で接続することもできます。

### 定期レポート

スキルが自動で実行されることはありません。自動化するには、エージェントのスケジュール機能や cron ジョブを使ってください。設定例は次のとおりです。

| タイミング・条件 | スキル |
| :--- | :--- |
| 毎週月曜 9:00 | `weekly-marketing-performance` |
| 毎日 9:00 | `daily-marketing-pulse` |
| ROAS が 20% 超低下 | `weekly-marketing-performance` の後、該当チャネルを分析 |
| コンバージョン率が 15% 超低下 | `funnel-analysis` |
| クリック率が 15% 超低下 | `google-creative-analysis` または `meta-creative-analysis` |
| 広告費が予算を 30% 超過 | `budget-optimization` |

## 広告プラットフォームと Attribuly の ROAS を比較する

広告プラットフォームと Attribuly では、注文の貢献度を割り当てる方法が異なるため、ROAS が一致しないことがよくあります。スキルはこの差を、原因を調べる手がかりとして使います。

| プラットフォームの ROAS | Attribuly の ROAS | 考えられること | 対応 |
| :--- | :--- | :--- | :--- |
| 1.5 未満 | 2.5 超 | プラットフォームがキャンペーンを過小評価している可能性 | すぐに停止せず、購入検討の初期段階での役割を確認する |
| 3.0 超 | 1.5 未満 | プラットフォームが自社の貢献を過大評価している可能性（指名検索やリターゲティングに多い） | 予算を据え置き、増分効果をテストする |
| 2.5 超 | 2.5 超 | どちらのデータでも好調 | 段階的な増額を検討する |
| 1.0 未満 | 1.0 未満 | どちらのデータでも不調 | 広告費を減らすか、クリエイティブやオーディエンスを変更する |

これらのしきい値は初期値です。利益率や損益分岐点となる ROAS に合わせて調整してください。

## 指標

| 指標 | 定義 |
| :--- | :--- |
| ROAS | アトリビューション売上 ÷ 広告費 |
| 新規顧客 ROAS（ncROAS） | 新規顧客によるアトリビューション売上 ÷ 広告費 |
| MER | 総売上 ÷ 総マーケティング費 |
| CPA | 広告費 ÷ コンバージョン数 |
| コンバージョン率（CVR） | コンバージョン数 ÷ クリック数 |
| LTV | 総売上 ÷ ユニーク顧客数 |
| 純利益 | 売上 − 送料 − 広告費 − 商品原価 − 税金 − 手数料 |

## API の初期設定

| 項目 | 初期値 |
| :--- | :--- |
| ベース URL | `https://data.api.attribuly.com` |
| 認証 | `ApiKey` リクエストヘッダー |
| API バージョン | `v2-4-2` |
| アトリビューションモデル | `linear` |
| コンバージョン目標 | `purchase` |
| 1 ページの件数 | `100` |

エンドポイントとレート制限については、[開発者向けドキュメント](https://developer.attribuly.com/)をご覧ください。

## データとプライバシー

- スキルはテキストファイルであり、それ自体がデータを収集することはありません。
- エージェントは Attribuly からデータを取得し、お使いの AI モデルに渡します。モデルをローカルで実行している場合を除き、**指標データはモデルの提供元に送信されます**。事前に提供元のデータポリシーをご確認ください。
- データベースに接続する場合は、必要なテーブルだけを閲覧できる読み取り専用アカウントを使用してください。

## 制限事項

- **アトリビューションは増分効果を示すものではありません。** 注文への貢献度を割り当てるもので、広告が注文を生んだことの証明にはなりません。大きな予算判断には、ホールドアウトテストや地域別テストを行ってください。
- **結果は設定に左右されます。** UTM の欠落、計測漏れ、商品原価の未登録は、ROAS や利益の数値に影響します。
- **AI エージェントは間違えることがあります。** 予算を変更する前に、重要な数値を Attribuly の管理画面で確認してください。
- **TikTok 広告専用のスキルはまだありません。**

## よくある質問

### Meta が報告する売上が、Shopify で Meta に割り当てられた売上より多いのはなぜですか？

Meta と Shopify では、アトリビューション期間とルールが異なります。Meta はクリックだけでなく、広告を見た後の購入も計上できますが、ほかのツールでは同じ注文が別のチャネルに割り当てられることがあります。計測漏れやイベントの重複によって、差がさらに広がる場合もあります。`attribution-discrepancy` スキルは、こうした原因を順に確認します。

### Attribuly の Enterprise プランがなくても使えますか？

分析ロジックを読んだり、応用したりすることはできます。ただし、そのまま動かすには Attribuly API が必要で、API の利用には Enterprise が必要です。7 日間の Enterprise トライアルでも API を利用できます。

### WooCommerce に対応していますか？

はい。詳しくは [WooCommerce 連携](https://attribuly.com/integrations/woocommerce/)をご覧ください。

### 広告キャンペーンが変更されることはありますか？

スキルは、データの分析と提案を行うように作られています。ただし、エージェントが実行できる操作は、接続しているほかのツールにも左右されるため、権限を確認してください。

## 今後の予定

`tiktok-ads-performance` · `creative-fatigue-detector` · `product-performance` · `customer-journey-analysis` · `ltv-analysis`

## 関連リポジトリ

| リポジトリ | 用途 | Attribuly アカウント |
| :--- | :--- | :--- |
| [`ecom-attribution-skills`](https://github.com/Attribuly-US/ecom-attribution-skills) | エクスポートした自社データを使い、アトリビューションレポートの照合、ピクセルとコンバージョン API の重複排除の確認、増分効果の測定を行う | 不要 |
| [`ecom-seo-geo-skills`](https://github.com/Attribuly-US/ecom-seo-geo-skills) | EC サイトの SEO 監査、AI 検索での露出の把握、競合ポリシーの比較を行う | 不要 |
| [`attribuly-setup`](https://github.com/Attribuly-US/attribuly-setup) | AI アシスタントの案内に沿って Attribuly を設定する | 必要 |

## サポートと貢献

- **Attribuly の設定：** [attribuly-setup](https://github.com/Attribuly-US/attribuly-setup)
- **製品サポート：** [Attribuly サポート](https://support.attribuly.com/en/)
- **不具合の報告・ご提案：** [issue を作成](https://github.com/Attribuly-US/ecommerce-dtc-skills/issues)してください。API キーやストアのデータは記載しないでください。

## ライセンス

[Apache 2.0](LICENSE)
