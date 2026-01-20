# PMDA Cardiovascular Clinical Trial Protocol Skill

## 概要

このスキルは、PMDA（医薬品医療機器総合機構）の要件に準拠した循環器領域の臨床試験プロトコル作成を支援します。

## 特徴

- **ICH M11 (CeSHarP)** テンプレート準拠
- **PMDA Early Consideration** 統合（ATTR-CM、PAH）
- **FDA/EMA** ガイダンス参照
- **ICH E9(R1)** Estimand Framework対応
- 日英バイリンガル対応

## 対応疾患領域

| 疾患 | 推奨主要評価項目 | PMDA EC |
|------|----------------|---------|
| 心不全 | CV死亡＋HF入院 | - |
| ATTR-CM | 死亡＋CV入院 | ✓ |
| PAH | M/Mイベント | ✓ |
| IHD/ACS | MACE | - |
| PAD | MACE/MALE | - |

## ディレクトリ構造

```
pmda-cardiology-protocol-skill/
├── SKILL.md                    # スキル定義ファイル
├── README.md                   # このファイル
├── references/
│   └── REFERENCE_CATALOG.md    # 参照資料カタログ
└── templates/
    ├── synopsis_template.md     # Synopsis テンプレート
    ├── estimand_example.md      # Estimand 定義例
    ├── schedule_of_activities.md # SoA テンプレート
    └── bleeding_definitions.md  # 出血基準定義
```

## 使用方法

### 基本的な使い方

1. 対象疾患のPMDA Early Consideration有無を確認
2. 疾患別の推奨評価項目を参照
3. テンプレートを使用してプロトコル作成
4. PMDA特有要件（国際共同治験、日本人症例数等）を確認

### トリガーパターン

以下のキーワードでスキルが発動します：

- 循環器/心血管/cardiac/cardiovascular プロトコル
- 心不全/HF 治験
- ATTR-CM/心アミロイドーシス
- PAH/肺動脈性肺高血圧症
- ACS/急性冠症候群
- PAD/末梢動脈疾患
- PMDA準拠/国際共同治験

## テンプレート

### Synopsis テンプレート (`templates/synopsis_template.md`)

ICH M11準拠の日英バイリンガルSynopsisテンプレート。
疾患別の推奨評価項目例を含む。

### Estimand 定義例 (`templates/estimand_example.md`)

ICH E9(R1)準拠のEstimand定義テンプレート。
心不全、ATTR-CM、PAH、IHD/ACS各疾患の詳細例を提供。

### Schedule of Activities (`templates/schedule_of_activities.md`)

疾患別SoAテンプレート：
- Template A: 心不全試験
- Template B: ATTR-CM試験
- Template C: PAH試験
- Template D: ACS/IHD試験

### 出血基準定義 (`templates/bleeding_definitions.md`)

循環器臨床試験で使用される主要な出血基準：
- BARC (Bleeding Academic Research Consortium)
- TIMI (Thrombolysis In Myocardial Infarction)
- GUSTO (Global Use of Strategies to Open Occluded Arteries)
- ISTH (International Society on Thrombosis and Hemostasis)

## 参照資料

### 規制文書

- ICH M11 Guideline (Step 4, 2025/11)
- PMDA Early Consideration: ATTR-CM (2024/12)
- PMDA Early Consideration: PAH (2025/1)
- FDA Heart Failure Endpoints Guidance
- EMA Chronic Heart Failure Guideline

### 詳細カタログ

`references/REFERENCE_CATALOG.md` に全参照資料のURLと要約を収録。

## 注意事項

- このスキルは参照情報の提供を目的としています
- 個別の開発計画についてはPMDA対面助言の活用を推奨します
- 規制要件は随時更新されるため、最新情報を確認してください

## バージョン履歴

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01-20 | 初期リリース |

---

*Developed for PMDA cardiovascular clinical trial protocol development support*
