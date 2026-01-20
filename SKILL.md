---
name: pmda-cardiology-protocol
description: PMDA準拠の循環器臨床試験プロトコル作成支援。ICH M11テンプレート、PMDA Early Consideration（ATTR-CM、PAH）、FDA/EMAガイダンスを統合。「循環器」「心血管」「cardiac」「cardiovascular」「心不全」「ATTR-CM」「PAH」「ACS」「PAD」「プロトコル」「治験計画」などのキーワードで発動。
---

# PMDA Cardiovascular Clinical Trial Protocol Skill

## Overview

このスキルは、日本PMDA要件に準拠した循環器領域の臨床試験プロトコル作成を支援する。ICH M11（CeSHarP）テンプレートを基盤とし、PMDAのEarly Consideration、FDA/EMAガイダンス、ACC/AHAエンドポイント定義を統合している。

## Trigger Patterns

以下のパターンでこのスキルを使用：
- 「循環器」「心血管」「cardiac」「cardiovascular」関連のプロトコル作成
- 心不全、虚血性心疾患、ACS、PAD、ATTR-CM、PAH関連の治験計画
- PMDA要件への適合確認
- ICH M11準拠プロトコル作成
- 国際共同治験（MRCT）の日本パート設計

## Supported Disease Areas

| 疾患領域 | 英語表記 | PMDA EC有無 | 推奨主要評価項目 |
|---------|---------|------------|----------------|
| 心不全 | Heart Failure | なし | CV死亡＋HF入院複合 |
| 虚血性心疾患 | Ischemic Heart Disease | なし | MACE |
| 急性冠症候群 | Acute Coronary Syndrome | なし | MACE |
| 末梢動脈疾患 | Peripheral Artery Disease | なし | MACE/MALE |
| 心アミロイドーシス | ATTR-CM | あり(2024/12) | 死亡＋CV入院複合 |
| 肺動脈性肺高血圧症 | PAH | あり(2025/1) | M/Mイベント |

---

## Protocol Structure (ICH M11 Based)

### Section 1: Protocol Summary
```
1.1 Protocol Synopsis
1.2 Trial Schema (図式化)
1.3 Schedule of Activities (SoA)
```

### Section 2: Introduction
```
2.1 Purpose of the Trial
2.2 Risk-Benefit Assessment
```

### Section 3: Trial Objectives and Associated Estimands
**重要**: ICH E9(R1) Estimand Framework準拠

各Objectiveに対し定義：
- Population（対象集団）
- Treatment（治療）
- Endpoint（評価項目）
- Population-level Summary（集団レベル要約）
- Intercurrent Events + Strategy（中間事象と対応戦略）

### Section 4: Trial Design
```
4.1 Overall Design
4.2 Scientific Rationale
4.3 Primary Hypothesis
```

### Section 5: Trial Population
```
5.1 Inclusion Criteria
5.2 Exclusion Criteria
5.3 Lifestyle/Dietary Restrictions
5.4 Screen Failures
```

### Section 6-14: [Standard ICH M11 Sections]

---

## Disease-Specific Endpoint Guidance

### 心不全（HF）

**推奨主要評価項目**:
1. CV死亡＋HF入院複合（最も推奨）
2. 症状・機能改善（KCCQ等）のみでも承認可能（FDA明示）

**副次評価項目候補**:
- 総入院回数
- 初回入院までの時間
- NT-proBNP変化
- NYHA機能分類変化
- 6MWD変化
- KCCQ-CSS/OSS

**注意事項**:
- 症状改善のみの場合、死亡リスク増加がないことの確認必要
- HFrEF/HFpEFで同様の原則適用

### ATTR-CM（PMDA EC準拠）

**推奨主要評価項目**:
1. 死亡（全死亡/心血管死）
2. 死亡＋心血管入院/緊急受診の複合

**運動耐容能・QOL・バイオマーカー**:
- 現時点では主要評価項目構成要素として非推奨
- 副次/探索的評価項目として有用

**評価期間**: 概ね30カ月

**国際共同治験の留意点**:
- 全体集団と日本人集団の一貫性必須
- 日本人目標症例数：一貫性が示される確率を考慮

### PAH（PMDA EC準拠）

**推奨主要評価項目**:
1. M/Mイベント（死亡＋PAH臨床的悪化）- 最も推奨
2. PVR（肺血管抵抗）
3. 6MWD（近年は非推奨傾向）

**M/Mイベント構成要素**:
- 死亡
- PAH悪化による入院
- 肺移植
- 適切に定義された疾患進行

**評価期間**:
- M/M: event-driven
- PVR/6MWD: 24週間程度
- 安全性: 52週以上

**小児開発**: 成人と並行した開発計画を強く推奨

### IHD/ACS

**推奨主要評価項目**:
- MACE（心血管死＋非致死的MI＋非致死的脳卒中）
- 個別構成要素も評価

**出血評価**:
- TIMI基準
- GUSTO基準
- BARC基準

### PAD

**推奨主要評価項目**:
- MACE
- MALE（大切断＋急性下肢虚血＋血行再建）
- Amputation-free survival

**機能評価**:
- 歩行距離・時間
- Rutherford分類
- ABI/TBI

---

## PMDA-Specific Requirements

### 1. 国際共同治験（MRCT）の留意点

- **一貫性評価**: 全体集団と日本人集団の結果一貫性
- **日本人症例数**: 一貫性が示される確率を統計的に考慮
- **用法・用量**: 日本人での曝露量確認
- **同時申請**: 海外試験との時間差を最小化

### 2. 対面助言推奨事項

以下の場合はPMDA対面助言を強く推奨：
- 試験デザインの妥当性確認
- 主要評価項目の選択
- 日本人症例数設定
- 外部対照試験の計画
- 小児開発計画

### 3. Early Consideration参照

開発計画立案時に該当疾患のEarly Considerationを確認：
- ATTR-CM: https://www.pmda.go.jp/files/000272944.pdf
- PAH: https://www.pmda.go.jp/files/000272998.pdf
- その他: https://www.pmda.go.jp/rs-std-jp/standards-development/guidance-guideline/0003.html

---

## Protocol Templates

### Synopsis Template (Japanese/English)

[参照: /templates/synopsis_template.md]

### Schedule of Activities

[参照: /templates/schedule_of_activities.md]

### Estimand Definition Example

[参照: /templates/estimand_example.md]

### Bleeding Definitions

[参照: /templates/bleeding_definitions.md]

---

## Workflow

### Phase 1: 初期計画（開発戦略）

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. 疾患領域確認                                                  │
│    └─ PMDA Early Consideration有無確認                          │
│       ├─ あり → EC内容を基に設計                                │
│       └─ なし → FDA/EMAガイダンス＋類似薬審査報告書参照         │
├─────────────────────────────────────────────────────────────────┤
│ 2. 開発戦略決定                                                  │
│    ├─ 単独試験 vs 国際共同治験                                  │
│    ├─ Phase II/III戦略                                          │
│    └─ 対面助言の要否判断                                        │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 2: プロトコル設計

```
┌─────────────────────────────────────────────────────────────────┐
│ 3. 主要評価項目選択                                              │
│    └─ 疾患別推奨に基づき選択                                    │
│       ├─ 複合評価項目の構成要素定義                             │
│       └─ 代替評価項目の妥当性確認                               │
├─────────────────────────────────────────────────────────────────┤
│ 4. Estimand定義（ICH E9(R1)準拠）                                │
│    ├─ Population定義                                            │
│    ├─ Treatment condition定義                                   │
│    ├─ Endpoint定義                                              │
│    ├─ Population-level summary定義                              │
│    └─ Intercurrent events + Strategy定義                        │
├─────────────────────────────────────────────────────────────────┤
│ 5. 試験デザイン詳細                                              │
│    ├─ 症例数設計                                                │
│    ├─ 無作為化・盲検化                                          │
│    └─ Schedule of Activities作成                                │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 3: プロトコル作成

```
┌─────────────────────────────────────────────────────────────────┐
│ 6. ICH M11構造適用                                               │
│    └─ 14セクション構造でプロトコル作成                          │
│       ├─ Synopsis（日英併記推奨）                               │
│       ├─ Trial Schema（図式化）                                 │
│       └─ 詳細セクション                                         │
├─────────────────────────────────────────────────────────────────┤
│ 7. PMDA要件チェック                                              │
│    ├─ 国際共同治験の一貫性評価方法                              │
│    ├─ 日本人症例数の妥当性                                      │
│    └─ 安全性評価期間                                            │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 4: レビュー・承認

```
┌─────────────────────────────────────────────────────────────────┐
│ 8. 内部レビュー                                                  │
│    ├─ 医学的・科学的妥当性                                      │
│    ├─ 規制要件適合性                                            │
│    └─ 実施可能性                                                │
├─────────────────────────────────────────────────────────────────┤
│ 9. 規制当局相談（必要時）                                        │
│    ├─ PMDA対面助言                                              │
│    └─ FDA Pre-IND/EOP2 Meeting                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 使用例

### 例1: ATTR-CM新薬第III相試験プロトコル作成

**リクエスト**: 
「ATTR-CM治療薬の第III相国際共同治験プロトコルを作成したい」

**スキル使用手順**:
1. PMDA ATTR-CM Early Considerationを参照
2. 推奨主要評価項目（死亡＋CV入院複合）を採用
3. 評価期間30カ月を基本に設計
4. 国際共同治験の一貫性評価方法を明記
5. `/templates/synopsis_template.md`を使用してSynopsis作成
6. `/templates/estimand_example.md`を参照してEstimand定義

### 例2: PAH治療薬探索的試験設計

**リクエスト**:
「PAH治療薬の第II相試験でPVRを主要評価項目として設計したい」

**スキル使用手順**:
1. PMDA PAH Early Considerationを参照
2. PVRの妥当性を確認（許容されるが、M/Mイベントが最も推奨）
3. 評価期間24週間を設定
4. Phase III移行時の評価項目変更を考慮
5. 右心カテーテル実施時点をSoAに明記

### 例3: 心不全試験のEstimand定義

**リクエスト**:
「心不全試験でCV死亡＋HF入院複合評価項目のEstimandを定義したい」

**スキル使用手順**:
1. `/templates/estimand_example.md`の心不全例を参照
2. 中間事象（死亡、試験中止、治療変更等）を特定
3. 各中間事象への対応戦略（treatment policy等）を定義
4. 感度分析計画を策定

---

## Templates Available

| テンプレート | ファイル | 用途 |
|------------|---------|------|
| Synopsis | `/templates/synopsis_template.md` | プロトコル概要作成 |
| Estimand定義 | `/templates/estimand_example.md` | ICH E9(R1)準拠Estimand |
| Schedule of Activities | `/templates/schedule_of_activities.md` | 評価スケジュール |
| 出血基準定義 | `/templates/bleeding_definitions.md` | BARC/TIMI/GUSTO/ISTH |

---

## References

### Regulatory Documents
- ICH M11 Guideline (Step 4, 2025/11)
- ICH M11 Template (Updated Step 2 Draft)
- ICH M11 Technical Specification
- PMDA Early Consideration: ATTR-CM (2024/12)
- PMDA Early Consideration: PAH (2025/1)
- FDA Heart Failure Endpoints Guidance (Draft, 2019)
- EMA Chronic Heart Failure Guideline (Rev.2, 2017)
- EMA Acute Heart Failure Guideline (Rev.1, 2015)

### Clinical Guidelines
- ACC/AHA ACS Guideline (2025)
- ACC/AHA PAD Guideline (2024)
- ESC Heart Failure Guidelines (2021, 2023 Focused Update)
- JCS肺高血圧症治療ガイドライン

### Endpoint Definitions
- Standardized Data Collection for Cardiovascular Trials Initiative
- BARC Bleeding Criteria (Circulation 2011)
- TIMI Bleeding Criteria
- GUSTO Bleeding Criteria
- ISTH Bleeding Criteria
- Universal Definition of MI
- ARC Stent Thrombosis Definition

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01-20 | 初期設計 |

---

*このスキルはPMDA循環器領域プロトコル作成支援用です。個別の開発計画についてはPMDA対面助言を活用してください。*
