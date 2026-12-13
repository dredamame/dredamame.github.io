# HidraSuppura - 化膿性汗腺炎臨床醫師診療決策與用藥指引

![Version](https://img.shields.io/badge/version-1.0.0-10b981?style=flat-square)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-slate?style=flat-square)
![Clinical Reference](https://img.shields.io/badge/Reference-Taiwan%20Dermatological%20Association-059669?style=flat-square)

**HidraSuppura** 是一套專為臨床醫師設計的化膿性汗腺炎（Hidradenitis Suppurativa, HS）數位診療決策與用藥知識庫。本工具參考《臺灣皮膚科醫學會化膿性汗腺炎臨床診療共識建議手冊》編撰，整合了疾病流行病學、臨床診斷標準、互動式嚴重度評估計算機、實證藥物劑量表以及外科與光電雷射處置指引，協助醫師在門診與臨床工作中快速檢索與量化評估。

---

## ✨ 核心功能模組

### 1. 流行病學與臨床診斷
* **流行病學摘要**：彙整台灣盛行率、男女比例差異、生活型態風險因子（肥胖、吸菸、飲食調整）及跨科別常見共病（心血管、代謝症候群、自體免疫與精神共病）。
* **臨床診斷要素**：明確定義好發部位、復發頻率（六個月內復發 $\ge 2$ 次）、典型病灶特徵（發炎性結節、膿瘍、竇道／通道、疤痕）及常見鑑別診斷。

### 2. 分期與動態量化評估工具
* **Hurley 疾病分期系統**：提供第 I 期至第 III 期的臨床特徵對照與對應治療方向。
* **互動式 IHS4 計算機**（International HS Severity Score System）：
  * 即時計算 `(結節數 × 1) + (膿瘍數 × 2) + (引流通道數 × 4)` 總分。
  * 自動判定嚴重度分級（輕微 $\le 3$ 分、中度 $4\text{--}10$ 分、重度 $\ge 11$ 分）並給予處置建議。
* **互動式 HiSCR 計算機**（Hidradenitis Suppurativa Clinical Response）：
  * 同步比對治療前基線（Baseline）與追蹤評估（Follow-up）之病灶數量。
  * 自動計算 AN 總數變化率，並逐項檢核三項達成標準（① AN 減少 $\ge 50\%$、② 膿瘍數無增加、③ 引流瘻管無增加），即時判定是否達成臨床反應（Responder）。

### 3. 完整藥物與劑量對照表
* 涵蓋局部抗生素、全身性抗生素、聯合抗生素、注射抗生素、全身性 A 酸、荷爾蒙治療、免疫抑制／調節劑、生物製劑及其他生物製劑／小分子抑制劑。
* 清楚標示建議給藥途徑、精確劑量頻次、實證證據等級與臨床注意事項警語（含藥物交互作用、禁忌症與育齡婦女避孕規範）。
* **行動裝置友善設計**：針對手機與平板螢幕設計左側「藥物名稱」凍結欄位（Sticky Column），橫向滑動檢視長段劑量與警語時仍可精準對照藥名。

### 4. 外科手術處置與光電雷射指引
* **外科處置與手術評估**（證據等級 4）：包含病灶內類固醇注射、切開與引流（I&D）、除頂術（Deroofing）與病灶切除、以及重度患者核心術式「全面切除」之圍手術期管理原則。
* **光電雷射與禁忌警語**（證據等級 4）：收錄 $\text{CO}_2$ 雷射治療、除毛雷射治療之適用情境，並明確標示「微波止汗加熱治療」之臨床禁用警語。

---

## 🛠️ 技術架構與特色

* **單一檔案架構（Zero-Dependency Deployment）**：全站 HTML、Tailwind CSS 配置、內嵌 SVG 圓形徽章 Favicon 與 JavaScript 互動邏輯均封裝於單一 `index.html` 檔案中，無需後端伺服器或複雜建置流程，診間電腦與行動裝置皆可秒開使用。
* **暗色醫療視覺介面（Dark Clinical UI）**：採用高對比深色 slate 底色搭配 emerald 醫療綠視覺強調，降低長時間門診閱覽的視覺疲勞。
* **觸控與鍵盤最佳化**：計算機輸入框支援 `inputmode="numeric"` 與觸控友善高度，搭配一鍵「重設」按鈕，方便門診連續評估不同病患。

---

## 🚀 GitHub Pages 部署方式

1. 於 GitHub 建立公開 Repository（建議命名為 `hidrasuppura`）。
2. 將本專案的 `index.html` 與 `README.md` 上傳至 `main` 分支根目錄。
3. 前往 Repository 的 **Settings** $\rightarrow$ **Pages**。
4. 在 **Build and deployment** 區塊中，將 Source 設為 `Deploy from a branch`，Branch 選擇 `main` 與 `/ (root)`，點擊 **Save**。
5. 等待約 1–2 分鐘，即可透過 `https://dredamame.github.io/hidrasuppura/` 存取線上版網頁。

---

## ⚠️ 臨床使用聲明與版權資訊

* **參考文獻**：臺灣皮膚科醫學會《[化膿性汗腺炎臨床診療共識建議手冊](https://www.derma.org.tw/clinical/index.php?t=39)》。
* **免責聲明**：本工具僅供醫療專業人員臨床決策參考，實際處方與治療計畫仍應依個別病患臨床狀況及最新藥品仿單為準。
* **版權所有**：HidraSuppura v1.0.0 &copy; 2026 [Dr. Edamame（毛豆小醫師）](https://dredamame.github.io/). All Rights Reserved.
