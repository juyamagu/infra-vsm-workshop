# VSM サンプル: 二次障害対応フロー

## 概要

基盤チームにおける二次障害対応フローの Value Stream Map です。外部 MSP からのエスカレーション受信から、根本原因特定、対応実施、事後報告書作成までの一連の流れを可視化しています。

### 現状の主要課題

- **情報収集の分断**: 監視ツール、ログ、変更履歴が異なる UI に分散し、初動で 5〜7 分のコンテキストスイッチが発生
- **Runbook の陳腐化**: 最新化遅延が中央値 90 日に達し、手順の信頼性が低下
- **属人化**: 特定シニアエンジニア 3 名に知識が集中し、対応時間にばらつき
- **事後報告書の負荷**: 平均作成時間 3.5 時間で、本来の復旧作業以外の非価値作業が大きい

### 主要メトリクス (現状)

| 指標                               | 現在値     | 目標値 (12 ヶ月) |
| ---------------------------------- | ---------- | ---------------- |
| 月間対応件数                       | 110 件     | -                |
| MTTR 中位値                        | 5 時間     | 2 時間           |
| MTTR 90 パーセンタイル             | 18 時間    | 6 時間           |
| 初動情報収集時間                   | 平均 18 分 | 5 分             |
| ログ不足による再エスカレーション率 | 12%        | 3%               |
| 事後報告書作成時間                 | 3.5 時間   | 1 時間           |
| 価値作業比率                       | 35%        | 60%              |

## Current State Map

- [Open in Mermaid Live](https://mermaid.live/edit#pako:eNqNVltPG0cU_ivWSqlaCYhn9uZdVamqVupLK1XkrXUf1pcASrCRsZu2CAnvBjB3oiiQFEcE6hBCAgmFNgQC_jHDrM2_yNzW7M6aUh6Qz5lz_-Z8s2NKtpjLK7Zy517xfnbQKZUT3_enC4nRSmag5IwM0h_f0R_Jn9MKcj8gbwp5HvJWgZ3AS6vnzQ3kneDaM7--jrwa8naQu4m8j8g9Siu_kDji7zag7l4VufvMvcZ9v8yUbuEPB_jZtJ2AuDbF5LNJVN2wE0kiR2NAEqP1ftafeIGPt3Ctgff-DAdQrw2gjqUVf24Snz5qT0xSU1qs-w9yG8g7SCvjYVOHJMMLB_5TF789w806Xnrb9k6pk5a8IYXNUNuzSf_V-vnRLvLISA6Qt0zGgB9-xNPH4aKALqpUY1GybMLvkTdHymptHrd3FrhX2F-L--cLuW6AAQkwaCd8bxI_38dLixdr0mQ0Otq1v9pbK8h7QPHzXvMKaKrz07r_YpfkFqk7Jrg27a81OXTReDqDexe573i2cBjj_4cxWFmH7eZD3Jjx1w7x_gt_9zBeWQC936i3Dje5HI1kUuhZ-2yaC1Vi8VUUcpNCfn600P73gNoAKAFkMpiZJz1PpaLn_fn7xdJdOvUfbv94k63BKtkHPLVwWW-AItQvC7wCPijBp9qJ9vaxv7JL921xHa89b818IBsQrTFFWzjZa--8ab2e8zdq4SGlYkOxyFD6K4VMsXiXVbf7BNe3palYdCqo6iJ3lmT26xP-yjt2__Qb4eB6PHgm7IiXGqj6QKxP2BHEUbfYJlR3UHWVWsJoJhhPBSg5Eezb2-Q6nfC5RHJ0cQGkdz5Hasl9pNYBoL379Z3LiBLmxIR2eXluwW6XAoY3G7nbFFf3NfLeMKYk-peEMcL3Qw22nNwejjrpO3ntnVGlO6MRjubktbfur5xKpdOq-LE_M3fxfCq-Vl3Gxih0phnc5-Zke6sqj41xJyfqkKlMgFAmQMB4lC7gVpXNOmagMZ595a--5BWSttob8xEiSIrohIhxYw9PNKQQlJjw3GNiH28XxF8MYIwFKRm_1Jbx7Lrcr8Heisa-_5jdV0Mu26B9cVd2R7Rud4Ri10Gb5zohq0Pen4uVR4R7r0dfk9DXKWM8uZj_m64fof2Hs1JdpvQmE4IVy301ZQDGMMdz-Gyex_TXjqh1bTkCQ5_OCw8jf7Gyed50ycvLJ5-A3ESKb7GiZtlyeOQzovX0hLQQ22YWmN3q1uI0fRaloUNKCXhv_vw4OjV6ViZfOZ9znk6gKtnJmf_aSajdNEmILxK9vbdIfSIG4CIUIuSiKkRViE7iM_p5wP5ngzOHH2qBnJHkbFTWuKgLUeeiIUSDi6YQTSGyxGYm0PKU4oXiSiFw-1RgmInKKS5aQrSEyKJbrC0raMsSbYFkoMjIiqykAEmh6AwVBAqWgZBr5yDcAQx3ICYPYMc0I2sCkwAdoAYKnkbtpAmwAVpHk5E1Ag8QAAIEIiCABBiBgoc3OuGNcBdquAs1OnfiI2IEwAKBLOiYCGxAAA4Q6EAxXqKxbfu-M1rOBwpIFL869yr5r3O5QKdmmNVQeagw0NFl4zqti6_eRWfEdeKqydWkuniD5FXuUHYH3bohCMZLB91qB_pVmdRYJjOmScU01qVG6VEGSkM5xS6XKvkeZThfGnaoqIxR67RSHswP59OKTX7mnNLdtJIujBOfEafwU7E4HLiVipWBQcW-49wbJVJlJOeU898OOYTzL00Ip-VL3xQrhbJi65CFUOwx5TfF7tWSfUlTg5qmA0tLgR7ld8UGOuxLQQ1aqqknoZa0zPEe5Q-WU-0DmmYCXddM3QCGpuvjnwDRl2pI)
- [Open in Mermaid Chart Playground](https://www.mermaidchart.com/play?utm_source=mermaid_live_editor&utm_medium=toggle#pako:eNqNVltPG0cU_isrV6naBxrP7nrtXVWpmpb0pZUq8lj3wWsMQVh2xaWoiiLh3RgM5qooJqkdcakhBGISCm3ABPxjhlmbf5G5mt1ZU8oD8jlz7t-cb_ZxJJ0fzESsSF9fXzKXzueGRoatZE5Rsqk_8pMTlpLJjiZz9HAom59KP0qNTSg_DmCL8Ul7eCz12yPy4wfyI_pLMgKdU-jOQNeF7hqwFLS8dtnahO4ZKr3yauvQLUF3Dzpb0P0InZNk5FeSif09BMTdLUDnkLqXmO_X9tg9dHqEXs1aiopKM1S-KMLCpqVEsRyMoeIY7Q_z3vQ2au6gUh0d_OkPoN0aQHucjHjlIjp_1pkuElNSrPMPdOrQPUpGnvhNUzgZWjzyXjro3QVq1dDyu457Tpz06B0prE1sL4rem_XLkwZ08UiOoLuCx4BWP6LZpr8oEONVaqEoaTrhD9At47LaW83O3iLz8vvrYf9MbrAXYEACTLUUzy2ijUO0vHRVlSajk9FW_-rsVKD7lODn7rMKSKrL85q33cC5eequCSrNetUWgy4YL0bhbkDnPcvmD2P8_zAGLeu401pF9TmveowOt73GcbgyAb1Xr7WPt5gcjBQn0NP26TQXC9jimyDkcQL55cli598jYgNUCaA4hZl6kvNEIng-kJnKj42Sqf_08Oe7dA3W8D6gmcXregWKauy6wBvgUyX4NEvp7Da9SoPs29I6qm60507xBgRrTJAWzg46e2_b-2Vvs-QfUiI0FBMPZWAyZ-fzo7S6xgtU25WmYpKpwIIDnXmc2atNe5X39P7F7viDx8LBbb8jWq7DwlO-Pn5HEEbdpJtQ2IOFNWKpBjOp4VSAkBPGvrOLr9MZm0sgRw8XgHtncySWzEdqHQDSu1fbu44oYY5NSJfX56ba61Ko_s2Gzi7B1dmH7lvKlFj_GjOG_35oYsvx7WGo476jt94ZTbozOuZoRl4H617lXCqdVMWOvbny1cZMeK16jI1S6FxL3OdWsbNTkMdGuZMRtc9UJkBVJkBAeZQs4E6BzjpkoFOefeOtvWYV4rY6mwsBIojy6JiIUf0ATdelEISYUPk5tg-3C8IvBjAei5SUX0oraH5d7tegb0X90HtO76shl22QvpgrvSN6rztCsOuizXKd4dXB789V5Rnm3tvR1yX0Y4QxXlwt_E3WD9P-6rxUV1x6kzHB8uW-mTIAZZhmGV0ssJhe9YRYl1YCMHwVY4X7kb-qbF22HPzysskrKjOR4pu0qHm6HC7-jGi_PMMthLaZBqa3ur00S55FaegqoQR0sHDZDE6NnE3gr5wvGE8rsIB3cu6_dlLV78ZxiC-Vvr57uD4eAzBR5aLKRI2LGhdTyufk84D-T4uzFDvUhWxLcjoo60yMcTHGRIOLBhPjXIxzkSaO20LLUvIXiim5wOwTwtAOygkmmlw0uUijm7QtU7Rl8rZAVChsWZGWFCDKFd2hAqGgGTC5dg_8Haj-Dvjkgdo1tWWNMBHoAE0oWBqtm0ZgA_SuxpY1HA8gAAEcESAgAYZQsPBGN7zh70Lzd6EF5459eAwBLODIgq4JxwYIcABHR-XjxRrLsqZS4xMZoVCx4vdUdjLz7eCg0Gk2tRqZGMkNd3XpsE7v4RvroTPCOn7V5GoSPbxB9CZ3VXYHvbrBCIZLB71qB7GbMmmhTPGQJhHSmEFNOpsaH_8-M6SIFMrQSDZrfWZG-_vNqGRD_bjBgwf3je-MkAFtqGvSr9_H1y_y5BOXc1xV)

```mermaid
graph TB
    Start([MSP からエスカレーション<br/>24/7])

    subgraph "ステップ1: 受信・初期トリアージ"
        S1[チケット受信<br/>平均: 2分<br/>待ち: 0分]
        S2[緊急度判定<br/>平均: 3分<br/>待ち: 0分]
        S3{担当者<br/>アサイン}
        S3a[即時対応可能<br/>40%]
        S3b[待機中メンバー呼出<br/>待ち: 15分<br/>30%]
        S3c[シニア確認待ち<br/>待ち: 45分<br/>30%]
    end

    subgraph "ステップ2: 情報収集"
        S4[監視ツール確認<br/>作業: 4分<br/>ツール切替: 2分]
        S5[ログ収集<br/>作業: 6分<br/>ツール切替: 2分]
        S6[直近変更履歴確認<br/>作業: 3分<br/>検索: 3分]
        S7{情報<br/>十分?}
        S7a[不足<br/>12%]
        S7b[十分<br/>88%]
        Rework1[MSP/アプリ再確認<br/>待ち: 25分]
    end

    subgraph "ステップ3: 診断・原因特定"
        S8[仮説立案<br/>作業: 8分]
        S9{Runbook<br/>存在?}
        S9a[あり・最新<br/>35%<br/>作業: 5分]
        S9b[あり・古い<br/>40%<br/>作業: 12分]
        S9c[なし<br/>25%<br/>作業: 25分]
        S10[検証・特定<br/>作業: 15分]
        S11{原因<br/>特定?}
        S11a[未特定<br/>8%]
        S11b[特定<br/>92%]
        Rework2[シニアエスカレーション<br/>待ち: 35分<br/>再診断: 20分]
    end

    subgraph "ステップ4: 対応実施"
        S12[対応手順確認<br/>作業: 5分]
        S13{承認<br/>必要?}
        S13a[緊急承認<br/>待ち: 15分<br/>20%]
        S13b[不要<br/>80%]
        S14[復旧作業実行<br/>作業: 30分<br/>中央値]
        S15[動作確認<br/>作業: 10分]
        S16{復旧<br/>成功?}
        S16a[失敗<br/>6%]
        S16b[成功<br/>94%]
        Rework3[再診断<br/>戻り時間: 40分]
    end

    subgraph "ステップ5: 記録・報告"
        S17[チケット更新<br/>作業: 8分]
        S18[事後報告書作成<br/>作業: 3.5時間<br/>待ち: 関係者確認 2時間]
        S19[ナレッジ登録<br/>作業: 15分<br/>実施率: 45%]
        S20[完了]
    end

    Start --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S3a
    S3 --> S3b
    S3 --> S3c
    S3a --> S4
    S3b --> S4
    S3c --> S4

    S4 --> S5
    S5 --> S6
    S6 --> S7
    S7 --> S7a
    S7 --> S7b
    S7a --> Rework1
    Rework1 --> S8
    S7b --> S8

    S8 --> S9
    S9 --> S9a
    S9 --> S9b
    S9 --> S9c
    S9a --> S10
    S9b --> S10
    S9c --> S10
    S10 --> S11
    S11 --> S11a
    S11 --> S11b
    S11a --> Rework2
    Rework2 --> S12
    S11b --> S12

    S12 --> S13
    S13 --> S13a
    S13 --> S13b
    S13a --> S14
    S13b --> S14
    S14 --> S15
    S15 --> S16
    S16 --> S16a
    S16 --> S16b
    S16a --> Rework3
    Rework3 --> S8
    S16b --> S17

    S17 --> S18
    S18 --> S19
    S19 --> S20

    classDef valueAdd fill:#90EE90
    classDef waste fill:#FFB6C6
    classDef waiting fill:#FFE4B5

    class S2,S4,S5,S6,S8,S10,S12,S14,S15 valueAdd
    class S1,S17,S18,S19,Rework1,Rework2,Rework3 waste
    class S3b,S3c,S13a waiting
```

## ボトルネック分析

### 🔴 Critical Bottlenecks

#### 1. 情報収集の分断 (ステップ 2)

**タグ**: `TOOL FRAG` / `INFO GAP`

- **現状**: 監視 (Zabbix/Nagios)、ログ (複数システム)、変更履歴 (ITSM) が別々の UI
- **影響**: 初動で平均 18 分、うち 7 分がツール切替とコンテキストスイッチ
- **頻度**: 全 110 件/月に影響
- **改善案**:
  - 統合初動ダッシュボード (監視アラート + 直近変更 + 担当者情報)
  - ログ統合基盤 (集約検索)
  - チケットからの直接リンク

**期待効果**: 初動時間 18 分 → 5 分 (△13 分 × 110 件 = 月間 24 時間削減)

#### 2. Runbook の陳腐化 (ステップ 3)

**タグ**: `STD GAP` / `HUMAN SINGLE POINT`

- **現状**: 最新化遅延中央値 90 日、最新 Runbook 利用率 35%
- **影響**: 古い/欠如 Runbook で診断時間 +7〜20 分
- **頻度**: 65% のケースで影響
- **改善案**:
  - Runbook バージョン管理 (Git 化)
  - インシデント完了時の更新プロセス組込 (5 分ルール)
  - レビュー SLA 設定 (14 日以内)

**期待効果**: 診断作業時間 20% 短縮、シニアエスカレーション率 8% → 3%

#### 3. 事後報告書の手動作成 (ステップ 5)

**タグ**: `REWORK` / `VIS LACK`

- **現状**: 平均 3.5 時間、うち 2 時間が関係者への確認待ち
- **影響**: 非価値作業が全体の 40% を占有
- **頻度**: 全件必須
- **改善案**:
  - テンプレート自動生成 (チケット情報 + タイムライン)
  - 関係者レビューフロー簡素化 (非同期承認)
  - 重要度別フォーマット (重大インシデント のみ詳細)

**期待効果**: 報告書作成時間 3.5h → 1h (△2.5h × 110 件 = 月間 275 時間削減)

### 🟡 Secondary Bottlenecks

#### 4. 担当者アサイン待ち (ステップ 1)

**タグ**: `WAIT` / `APPROVAL`

- 60% のケースで待機中メンバー呼出 or シニア確認待ち (平均待ち 15〜45 分)
- オンコール体制の最適化、エスカレーションマトリクス明確化で改善可能

#### 5. 緊急承認待ち (ステップ 4)

**タグ**: `APPROVAL`

- 20% のケースで緊急承認プロセス (平均 15 分待ち)
- 事前承認済み標準対応パターン拡充で削減可能

#### 6. ログ不足による再エスカレーション (ステップ 2 → Rework)

**タグ**: `INFO GAP`

- 12% のケースで情報不足により MSP/アプリチームへ再確認 (待ち 25 分)
- 監視設定改善、ログ収集スコープ拡張で削減

## 価値作業 vs 非価値作業の内訳

### 価値作業 (Value-Adding)

合計時間中央値: **約 105 分 (35%)**

- 緊急度判定: 3 分
- 監視ツール確認: 4 分
- ログ収集: 6 分
- 変更履歴確認: 3 分
- 仮説立案: 8 分
- 検証・特定: 15 分
- 対応手順確認: 5 分
- 復旧作業実行: 30 分
- 動作確認: 10 分
- ナレッジ登録: 15 分 (実施時)

### 非価値作業 (Non-Value-Adding)

合計時間中央値: **約 195 分 (65%)**

#### 待ち時間 (Waiting)

- 担当者アサイン待ち: 平均 20 分 (加重平均)
- 情報再確認待ち: 25 分 (12% のケース)
- シニアエスカレーション待ち: 35 分 (8% のケース)
- 緊急承認待ち: 15 分 (20% のケース)
- 関係者確認待ち (報告書): 120 分

#### 再作業・ムダ (Waste)

- ツール切替コスト: 7 分
- 古い Runbook 調整: +7 分 (65% のケース)
- 診断失敗後の再試行: 20 分 (8% のケース)
- 復旧失敗後の再診断: 40 分 (6% のケース)
- チケット更新・報告書作成: 3.5 時間

## 改善シナリオ (To-Be の方向性)

### Quick Wins (1〜3 ヶ月)

1. **統合初動パネル作成** (手動 Wiki ベース)

   - 監視アラート、直近変更、担当者連絡先を 1 ページ集約
   - 初動時間 18 分 → 10 分

2. **Runbook 最新化キャンペーン**

   - 上位 20 パターン (頻度 80%) を優先更新
   - 診断時間 15% 短縮

3. **報告書テンプレート簡素化**
   - 重要度別フォーマット導入
   - 作成時間 3.5h → 2.5h

### 中期改善 (3〜6 ヶ月)

1. **ログ統合基盤導入**

   - 横断検索、コンテキスト保持
   - ログ収集時間 6 分 → 2 分

2. **Runbook Git 管理 + レビューフロー**

   - バージョン管理、更新 SLA (14 日)
   - 最新 Runbook 利用率 35% → 70%

3. **事後報告書自動生成 (ベータ)**
   - チケット情報からドラフト生成
   - 作成時間 2.5h → 1.5h

### 長期改善 (6〜12 ヶ月)

1. **統合オブザーバビリティプラットフォーム**

   - 監視・ログ・トレース統合
   - 初動時間 10 分 → 5 分

2. **自動診断アシスト (AI/ML)**

   - 過去パターン学習、推奨アクション提示
   - 診断時間 20% 短縮

3. **SRE プラクティス導入**
   - SLI/SLO 定義、エラーバジェット
   - インシデント根本原因撲滅で件数自体削減

## ワークショップでの討議ポイント

### 討議テーマ

1. **最優先で取り組むべきボトルネックは?**

   - 投資対効果 (削減時間 × 頻度)
   - 実装難易度
   - チーム士気への影響

2. **Runbook 最新化を組織文化にするには?**

   - インセンティブ設計
   - 更新プロセスの組込箇所
   - 品質基準

3. **事後報告書は本当に必要か?**

   - 監査要件 vs 実運用価値
   - 簡素化できる部分
   - 自動化の範囲

4. **情報統合の段階的アプローチは?**
   - Wiki 手動 → ダッシュボード → 統合プラットフォーム
   - 各段階の投資と効果

### 測定すべき指標 (改善後)

- **MTTR 中位値**: 月次トラッキング
- **初動情報収集時間**: サンプリング測定
- **Runbook 利用率・最新率**: 自動集計
- **再エスカレーション率**: チケット分析
- **報告書作成時間**: 工数記録
- **価値作業比率**: 四半期 VSM レビュー

---

## 付録: タイムライン可視化

### 典型的なインシデント (中位値ケース)

```mermaid
gantt
    title 二次障害対応タイムライン (MTTR 5h ケース)
    dateFormat HH:mm
    axisFormat %H:%M

    section 受信・トリアージ
    チケット受信           :done, t1, 00:00, 2m
    緊急度判定             :done, t2, after t1, 3m
    担当者アサイン待ち     :crit, w1, after t2, 15m

    section 情報収集
    監視ツール確認         :active, t3, after w1, 4m
    ツール切替             :crit, w2, after t3, 2m
    ログ収集               :active, t4, after w2, 6m
    ツール切替             :crit, w3, after t4, 2m
    変更履歴確認           :active, t5, after w3, 3m
    検索時間               :crit, w4, after t5, 3m

    section 診断
    仮説立案               :active, t6, after w4, 8m
    Runbook 確認 (古い)    :active, t7, after t6, 12m
    検証・特定             :active, t8, after t7, 15m

    section 対応
    対応手順確認           :active, t9, after t8, 5m
    復旧作業               :active, t10, after t9, 30m
    動作確認               :active, t11, after t10, 10m

    section 記録
    チケット更新           :t12, after t11, 8m
    報告書作成             :t13, after t12, 210m
    関係者確認待ち         :crit, w5, after t12, 120m
    ナレッジ登録           :t14, after t13, 15m
```

### 目標タイムライン (To-Be: MTTR 2h)

```mermaid
gantt
    title 改善後タイムライン (目標 MTTR 2h)
    dateFormat HH:mm
    axisFormat %H:%M

    section 受信・トリアージ
    チケット受信           :done, t1, 00:00, 2m
    緊急度判定             :done, t2, after t1, 3m
    担当者自動アサイン     :t2a, after t2, 2m

    section 情報収集
    統合ダッシュボード確認 :active, t3, after t2a, 5m

    section 診断
    仮説立案               :active, t4, after t3, 8m
    Runbook 確認 (最新)    :active, t5, after t4, 5m
    検証・特定             :active, t6, after t5, 12m

    section 対応
    対応手順確認           :active, t7, after t6, 5m
    復旧作業               :active, t8, after t7, 25m
    動作確認               :active, t9, after t8, 10m

    section 記録
    チケット更新           :t10, after t9, 8m
    報告書自動生成         :t11, after t10, 60m
    ナレッジ自動登録       :t12, after t11, 5m
```

**削減時間**: 300 分 → 120 分 (△180 分 = △60%)

---

この VSM は Current State の分析と改善機会の特定を目的としています。ワークショップでは参加者が実際のフローを歩きながら、各ステップの価値・非価値を議論し、優先度付けを行います。
