# PMDA循環器プロトコルスキル 参照資料カタログ

最終更新: 2026-01-20

## 1. ICH M11 CeSHarP（臨床電子構造化プロトコル）

### 1.1 ICH M11 Guideline (Step 4 Final)
- **発行日**: 2025年11月19日
- **URL**: https://database.ich.org/sites/default/files/ICH_Step4_M11_Final_Guideline_2025_1119.pdf
- **概要**: プロトコルテンプレート・技術仕様の設計原則
- **主要原則**:
  - Build common core content
  - Serve stakeholders
  - Define content for electronic exchange
  - Design for content re-use
  - Maintain flexibility

### 1.2 ICH M11 Template (Updated Step 2 Draft)
- **発行日**: 2025年2月3日
- **URL**: https://www.fda.gov/media/164117/download
- **構造**: 14セクション（全57ページ）
  - 0: Foreword
  - 1: Protocol Summary (Synopsis, Schema, Schedule of Activities)
  - 2: Introduction (Purpose, Risk-Benefit Assessment)
  - 3: Trial Objectives and Associated Estimands
  - 4: Trial Design
  - 5: Trial Population
  - 6: Trial Intervention and Concomitant Therapy
  - 7: Participant Discontinuation
  - 8: Trial Assessments and Procedures
  - 9: Adverse Events
  - 10: Statistical Considerations
  - 11: Trial Oversight
  - 12: Appendix: Supporting Details
  - 13: Appendix: Glossary
  - 14: Appendix: References

### 1.3 ICH M11 Technical Specification (Step 4 Final)
- **発行日**: 2025年11月19日
- **URL**: https://database.ich.org/sites/default/files/ICH_Step4_M11_Final_TechnicalSpecification_2025_1119.pdf
- **概要**: データ要素の詳細定義
- **特徴**:
  - Term, Data Type, Conformance, Cardinality定義
  - ICH controlled terminology管理
  - NCI Thesaurus C-code対応
  - CDISC連携

---

## 2. PMDA Early Consideration（循環器関連）

### 2.1 トランスサイレチン型心アミロイドーシス（ATTR-CM）
- **発行日**: 2024年12月26日
- **発行部署**: 新薬審査第二部
- **URL**: https://www.pmda.go.jp/files/000272944.pdf
- **English**: https://www.pmda.go.jp/files/000273604.pdf

#### 主要ポイント
1. **対象患者**: 野生型TTR・変異型TTR両方
2. **主要評価項目推奨**:
   - 死亡（全死亡/心血管死）
   - 死亡＋生命予後関連イベント複合評価項目（入院・緊急受診）
3. **運動耐容能・QOL・バイオマーカー**: 現時点では主要評価項目構成要素として非推奨、副次/探索的評価項目として有用
4. **評価期間**: 概ね30カ月程度（過去開発例）
5. **国際共同治験**: 本邦単独での検証的試験実施困難な場合に推奨
6. **診療体系変化への対応**: 早期診断増加・死亡率低下を考慮したエンリッチメント戦略

### 2.2 肺動脈性肺高血圧症（PAH）
- **発行日**: 2025年1月7日
- **発行部署**: 新薬審査第二部
- **URL**: https://www.pmda.go.jp/files/000272998.pdf
- **English**: https://www.pmda.go.jp/files/000273753.pdf

#### 主要ポイント
1. **治療目標**: 生命予後の改善
2. **主要評価項目**:
   - 推奨: M/Mイベント（死亡＋PAH臨床的悪化の複合）
   - 代替: PVR（肺血管抵抗）、6MWD（6分間歩行距離）
3. **評価項目詳細**:
   - M/Mイベント: event-driven設計を考慮
   - PVR: 客観的指標、予後との相関あり、体表面積補正（PVRI）検討
   - 6MWD: 年齢・身長・学習効果の影響、近年は主要評価項目として非推奨
4. **評価期間**:
   - M/M: event-driven
   - PVR/6MWD: 24週間程度
   - 安全性: 52週以上投与データ必要
5. **小児開発**: 成人と並行した開発計画策定を強く推奨

---

## 3. FDA Cardiovascular Guidance

### 3.1 Heart Failure Endpoints (Draft Guidance)
- **発行日**: 2019年6月（Draft）
- **URL**: https://www.fda.gov/media/128372/download
- **対象**: HFrEF, HFpEF両方

#### 主要ポイント
1. **承認基準の明確化**:
   - 症状・身体機能改善のみでも承認可能
   - 生存率・入院率改善は必須ではない
2. **死亡データの目的**:
   - 有効性の主要評価項目
   - 安全性評価項目（死亡リスク増加がないことの確認）
3. **有効性評価項目**:
   - 症状（呼吸困難、倦怠感、浮腫）
   - 機能（歩行、運動、日常生活動作）
   - NYHA機能分類
   - 運動耐容能
   - 日常活動（加速度計データ含む）
4. **入院・外来介入**: 重要な臨床アウトカム
5. **バイオマーカー**: 現時点で心不全の代替エンドポイントとして検証されたものなし

---

## 4. EMA CHMP Scientific Guidelines（循環器関連）

### 4.1 Chronic Heart Failure Guideline (Rev.2)
- **発行日**: 2017年7月20日
- **発効日**: 2018年3月1日
- **文書番号**: CPMP/EWP/235/95, Rev.2
- **URL**: https://www.ema.europa.eu/en/documents/scientific-guideline/guideline-clinical-investigation-medicinal-products-treatment-chronic-heart-failure-revision-2_en.pdf

#### 主要ポイント
1. **対象患者の分類**:
   - HFrEF: LVEF <40%
   - HFmrEF: LVEF 40-49%
   - HFpEF: LVEF ≥50%
2. **主要治療目標**:
   - 心血管死亡の減少
   - 臨床状態悪化・入院の予防
3. **推奨エンドポイント**:
   - 死亡（全死亡または心血管死）
   - 心不全悪化（入院＋緊急受診）
   - 機能的状態（MVO2, 6MWT）: 特定集団で主要評価項目可
   - PRO（KCCQ, MLHFQ）: 副次的・支持的
4. **バイオマーカー**: 用量選択に有用、phase III主要評価項目として不可
5. **確認試験要件**:
   - 死亡/罹病率データ必須（承認前）
   - 6カ月以上の対照試験
   - 機能評価が主要評価項目の場合、CV安全性データ必要
6. **特記事項**:
   - 再発HF入院の複合評価項目可（要相談）
   - 地域間の入院閾値差に注意

### 4.2 Acute Heart Failure Guideline (Rev.1)
- **発行日**: 2015年
- **文書番号**: CPMP/EWP/2986/03 Rev.1
- **URL**: https://www.ema.europa.eu/en/clinical-investigation-medicinal-products-treatment-acute-heart-failure-scientific-guideline

---

## 5. ACC/AHA Clinical Guidelines（エンドポイント定義参照用）

### 4.1 Acute Coronary Syndrome (2025)
- **発行**: 2025年2月
- **URL**: https://www.ahajournals.org/doi/10.1161/CIR.0000000000001309
- **主要内容**:
  - STEMI/NSTEMI管理
  - 抗血小板療法
  - 血行再建
  - 二次予防

### 4.2 Peripheral Artery Disease (2024)
- **発行**: 2024年5月
- **URL**: https://www.ahajournals.org/doi/10.1161/CIR.0000000000001251
- **主要エンドポイント**:
  - MACE (Major Adverse Cardiovascular Events)
  - MALE (Major Adverse Limb Events)
  - Amputation-free survival
  - Walking distance/time
  - QoL

---

## 6. 出血基準定義（Bleeding Classification）

### 6.1 BARC (Bleeding Academic Research Consortium)
- **発行日**: 2011年
- **文献**: Circulation 2011;123:2736-2747
- **URL**: https://www.ahajournals.org/doi/10.1161/circulationaha.110.009449
- **概要**: 現在最も推奨される標準化出血基準
- **分類**: Type 0-5の階層的分類
- **詳細**: `/templates/bleeding_definitions.md`参照

### 6.2 TIMI (Thrombolysis In Myocardial Infarction)
- **発行元**: TIMI Study Group
- **概要**: 血液検査値ベース（Hb/Hct低下量）
- **分類**: Major, Minor, Minimal
- **詳細**: `/templates/bleeding_definitions.md`参照

### 6.3 GUSTO (Global Use of Strategies to Open Occluded Arteries)
- **概要**: 臨床的基準ベース（予後との関連性高）
- **分類**: Severe/Life-threatening, Moderate, Mild
- **詳細**: `/templates/bleeding_definitions.md`参照

### 6.4 ISTH (International Society on Thrombosis and Hemostasis)
- **発行日**: 2005年
- **概要**: 心房細動・抗凝固療法試験で多用
- **分類**: Major, Clinically Relevant Non-Major, Minor
- **特徴**: Hb低下 ≥2 g/dL閾値
- **詳細**: `/templates/bleeding_definitions.md`参照

---

## 7. 標準エンドポイント定義

### 7.1 心不全関連
| エンドポイント | 定義 |
|--------------|------|
| CV Death | 心血管系に起因する死亡 |
| HF Hospitalization | 心不全悪化による入院（症状・徴候・検査・治療による定義） |
| Worsening HF | 心不全悪化イベント（入院＋緊急外来受診） |
| KCCQ | Kansas City Cardiomyopathy Questionnaire |
| 6MWD | 6-Minute Walk Distance |
| NT-proBNP | N-terminal pro B-type natriuretic peptide |

### 7.2 急性冠症候群関連
| エンドポイント | 定義 |
|--------------|------|
| MACE | 心血管死＋非致死的MI＋非致死的脳卒中 |
| MI | Universal Definition of MIに基づく |
| Stent Thrombosis | ARC定義 |
| Bleeding | TIMI/GUSTO/BARC基準 |

### 7.3 PAD関連
| エンドポイント | 定義 |
|--------------|------|
| ABI | Ankle-Brachial Index |
| MALE | 大切断＋急性下肢虚血＋血行再建 |
| Rutherford Classification | 跛行・CLI重症度分類 |
| WIfI | Wound, Ischemia, foot Infection分類 |

---

## 8. 関連ICHガイドライン（参照用）

| ガイドライン | 内容 | 関連性 |
|------------|------|-------|
| ICH E6(R3) | GCP | 試験実施品質 |
| ICH E8(R1) | 臨床試験デザイン | 試験設計原則 |
| ICH E9(R1) | 統計原則（Estimand含む） | Estimand framework |
| ICH E10 | 対照群選択 | 対照群設計 |
| ICH E17 | 国際共同治験 | MRCT設計 |
| ICH E11(R1) | 小児 | 小児開発 |

---

## 9. 参照資料のステータス

| 資料 | ステータス | スキルへの組込み |
|-----|----------|--------------|
| ICH M11 Guideline | 取得済（サマリー） | ○ |
| ICH M11 Template | 取得済（全文） | ○ |
| ICH M11 Tech Spec | 取得済（サマリー） | ○ |
| PMDA ATTR-CM EC | 取得済（全文） | ○ |
| PMDA PAH EC | 取得済（全文） | ○ |
| FDA HF Guidance | 取得済（全文） | ○ |
| EMA CHF Guideline | 取得済（全文） | ○ |
| 出血基準定義 | 作成済 | ○ |
| ACC/AHA ACS GL | 参照URL確認 | △（外部参照） |
| ACC/AHA PAD GL | 参照URL確認 | △（外部参照） |

**凡例**: ○=全文組込み可能、△=参照リンクのみ

---

## 10. 補完対象資料

1. **心不全Early Consideration**: 存在しない → FDA/EMAガイダンス＋審査報告書で補完済
2. **虚血性心疾患Early Consideration**: 存在しない → ACC/AHAガイドライン参照
3. **PAD Early Consideration**: 存在しない → ACC/AHA PADガイドライン参照
4. **EMA ACS Guideline**: 追加取得検討（必要時）
5. **小児循環器ガイダンス**: ICH E11(R1)参照、個別疾患は追加検討

---

*このカタログはスキル開発の参照資料として使用*
*最終更新: 2026-01-20*
