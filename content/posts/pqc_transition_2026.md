---
title: "2026 年 12 月美國 NSA 與 AI 企業加速後量子密碼（PQC）轉移聲明整理"
date: 2026-12-04T22:16:22+08:00
draft: false
categories: [security, Computer Science]
---

# 2026 年 12 月美國 NSA 與 AI 企業加速後量子密碼（PQC）轉移聲明整理

> **整理日期**：2026 年 12 月 4 日  
> **主題**：美國 NSA、CISA、ONCD、NIST 與主要 AI／科技巨頭針對後量子密碼（Post-Quantum Cryptography, PQC）發布提前準備與加速轉移聲明

---

## 一、事件核心摘要

2026 年 12 月初，美國 **國家安全局（NSA）**、**網路安全暨基礎設施安全局（CISA）** 與 **白宮國家網路總監辦公室（ONCD）** 發布罕見的聯合警告與資安建議，透露**前沿 AI 企業向美國政府負責任地揭露了「可能影響部分現行加密系統安全性的最新發現」**，呼籲國家安全系統（NSS）與各大組織**立即加速**導入後量子密碼標準。

隨後，**Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle**（部分報導亦提及 Meta）等主要科技與 AI 企業共同發表聯合聲明，表態強烈支持美國政府指引，並協助全球組織與政府盡速導入 NIST PQC 標準。

> **關鍵定調：目前加密系統並未被「一夜攻破」**
> - 美國政府機構、科技業者與獨立密碼學者皆明確強調，這些 AI 驅動的最新發現**「目前不構成立即且廣泛的威脅」（do not present an immediate and widespread threat）**。
> - 現行廣泛用於網路傳輸與金融交易的 **RSA-2048 與橢圓曲線加密（ECC）並未遭到實戰破解**。
> - 此次緊急動員的核心原因，在於 **AI 加速數學研究與密碼分析的速度遠超預期**，大幅壓縮了原本僅以量子電腦硬體進度估算的安全轉移視窗。

---

## 二、事件時間軸（2026 年 10 月 – 12 月）

| 日期 | 單位 / 企業 | 關鍵事件 |
| :--- | :--- | :--- |
| **2026/10/27** | **NIST** | 正式定案發布 **NIST IR 8547**（後量子密碼標準轉移指引），基準時程為 2030 年起棄用、2035 年全面禁用傳統易受量子威脅之公鑰演算法。 |
| **2026/11/30** | **Anthropic** | 公開 4 篇理論密碼學論文（主論文達 283 頁，題為 *Galactic quasi-polynomial quantum algorithms for integral and module lattices*）及逾 500 頁 **Lean 4** 形式化證明，揭露由內部未公開 Claude 模型協助發現針對結構化格問題（Module Lattices）的新理論量子演算法。專家評估屬「銀河級（Galactic）」演算法（對實際參數需超過 $2^{1000}$ 次量子運算），**對現行 ML-KEM / ML-DSA 標準零實際威脅**。 |
| **2026/12/01–02** | **NSA、CISA、ONCD** | 發布聯合聲明與 NSA 資安建議《*Immediate Actions to Push Toward Post-Quantum*》，證實前沿 AI 實驗室已向美國政府揭露影響部分現行加密系統的新發現，敦促立即加速 PQC 轉移。 |
| **2026/12/02–03** | **AI 與科技巨頭聯盟** | Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 等發表罕見聯合聲明，全力支持美國政府加速 PQC 轉移指引。 |
| **2026/12/03** | **NIST** | 發布《*Statement on Implications of Recent Research on Cryptographic Security*》，重申現行 PQC 標準安全無虞，但因應 AI 與量子研究加速，**將重新評估並即將公布更激進的傳統加密提前汰換時程**。 |
| **2026/12/03** | **Cloudflare** | 宣布啟動 **Project Quantum Leap**，將全網全面後量子化目標從 2029 年大幅提前至 **2027 年**，並預計於 2027 年初核發首批 PQC 憑證。 |
| **2026/12/03** | **英國 NCSC、德國 BSI** | 國際主要資安機構同步回應事件，確認現行 PQC 標準安全無虞，同時敦促企業立即盤點加密資產並加速轉移。 |

---

## 三、幕後脈絡與媒體揭露

### 1. 私下揭露與政府介入
- 據《金融時報》（*Financial Times*）與《紐約時報》（*The New York Times*）報導，觸發 NSA 緊急公告的主因，來自 **OpenAI 與 Anthropic 私下向美國政府揭露的敏感密碼分析突破**（不同於 Anthropic 11 月 30 日公開發表的格密碼論文）。
- 《紐約時報》指出，NSA 已要求 OpenAI 與 Anthropic **暫停部分內部密碼學研究**，並要求未來相關研究限縮於小型專責團隊，且須與政府密切協調。
- 知情人士向《金融時報》證實，這些私下揭露的發現**並未攻破 RSA-2048**。

### 2. 社群恐慌與業界澄清
- 消息公布初期，社群與市場一度傳出「AI 已破解 RSA 或加密貨幣演算法」等謠言並引發恐慌。
- **Cloudflare 執行長 Matthew Prince** 公開發文呼籲：
  > 「不要忽視、不要低估（Do not ignore this. Do not underestimate it.）。我們確實聽取了簡報，這是一件大事，目前無法透露所有細節，但迫切需要將加密系統轉移至後量子（或許更貼切地說是後 AI）標準。」
- 他同時澄清目前並非加密系統一夜崩潰，但強調「這不再只是演習（this is no longer a drill）」，企業不能再拖延升級。

### 3. 兩大結構性威脅疊加
- **AI 加速數學與密碼分析**：前沿 AI 模型展現出推進困難數學問題與輔助發現演算法的能力，使既有加密演算法的安全邊際與壽命更難預測。
- **「先竊取、後解密」（Harvest Now, Decrypt Later, HNDL）**：攻擊者今日即可攔截並儲存加密流量，等待未來量子運算或進階分析工具成熟後再解密，對具長期機密性的資料構成實質威脅。

---

## 四、各方立場與時程變化

### 1. 科技與 AI 企業聯合聲明重點
參與聯署企業包含 **Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle**（部分媒體報導亦納入 Meta），聲明核心內容如下：

> 「我們強烈支持美國政府發布的指引，敦促各組織轉向美國國家標準暨技術研究院（NIST）的後量子密碼（PQC）標準演算法，並盡可能加速轉移進程。我們正致力於協助全球組織與政府在網際網路上落實這項變革。」

### 2. 主要企業與國際機構動態

| 機構 / 企業 | 最新立場與時程調整 |
| :--- | :--- |
| **NIST（美國）** | 維持對已定案標準（FIPS 203 `ML-KEM`、FIPS 204 `ML-DSA`、`SLH-DSA`）的信心，但預告將**收緊原 IR 8547 的「2030 棄用／2035 禁用」傳統演算法汰換時程**。 |
| **Cloudflare** | 推出 **Project Quantum Leap**，全網 PQC 達標時間由 2029 年提前至 **2027 年**。目前約 73% 人類對 Cloudflare 網頁流量已在傳輸層啟用 PQC，下一步將於 2027 年初起全面推進 PQC 憑證與源站驗證。 |
| **Google / Microsoft** | 兩大雲端巨頭先前已將內部與基礎設施 PQC 轉移目標提前至 **2029 年**，此次聲明後再度重申加速推進立場。 |
| **Apple / Amazon** | 持續將 NIST PQC 標準整合至作業系統、開發框架與 AWS 雲端基礎設施，協助客戶提前對齊聯邦與業界合規里程碑。 |
| **NCSC（英國）** | 明確指出 Anthropic 論文對現行格密碼標準無實際威脅；維持既有高優先級系統於 **2031 年 1 月 1 日**前完成核心轉移的時程，強調 TLS PQC 設定與密碼敏捷性。 |
| **BSI（德國）** | 呼應美方加速呼籲，警告 AI 數學能力進展可能壓縮原本只依量子電腦估算的轉移視窗，敦促政府與企業立即展開密碼資產盤點。 |

---

## 五、NSA 行動指南與 CNSA 2.0 規格

### 1. 美國國家安全系統（NSS）CNSA 2.0 關鍵期限
- **2027 年 1 月 1 日**：所有**新採購**之國安系統與設備必須原生支援 CNSA 2.0。
- **2030 年 12 月 31 日**：無法支援 CNSA 2.0 的舊有設備與服務全面汰除；聯邦高價值資產完成關鍵金鑰建立之 PQC 轉移。
- **2031 年 12 月 31 日**：聯邦指定系統架構全面完成 PQC 數位簽章導入。

### 2. CNSA 2.0 核心演算法標準

| 用途 | CNSA 2.0 核准演算法 | 對應標準 |
| :--- | :--- | :--- |
| **金鑰封裝（Key Establishment）** | `ML-KEM-1024` | NIST FIPS 203 |
| **數位簽章（Digital Signatures）** | `ML-DSA-87` | NIST FIPS 204 |
| **軟體／韌體簽章** | `LMS`、`XMSS` | NIST SP 800-208 |
| **對稱加密與雜湊** | `AES-256`、`SHA-384` / `SHA-512` | 目前評估仍具抗量子安全性 |

### 3. NSA《Immediate Actions to Push Toward Post-Quantum》建議的 6 大立即步驟

1. **盤點密碼資產（建立 CBOM）**  
   全面清查內部與對外暴露系統所使用的密碼依賴（包含 TLS、SSH、IPsec、PKI 憑證、程式碼簽章、Wi-Fi 與身分驗證），標記傳統演算法（RSA、ECC、DH 等），並優先保護具長期保密需求的資料。
2. **升級傳輸層安全（TLS）**  
   全面升級至 **TLS 1.3** 並搭配合規密碼設定檔；在端到端純 PQC 普及前，立即部署**混合金鑰交換（Hybrid Key Exchange，結合傳統與 PQC 演算法）**，即時防範 HNDL 攻擊。
3. **轉換憑證授權單位（CA）與信任根**  
   規劃並導入支援 PQC 的 CA 架構與信任錨點（Trust Anchors），準備以抗量子演算法重新簽發數位憑證。
4. **優先強化硬體信任根與韌體／軟體簽章**  
   硬體信任根與韌體驗證機制在設備部署後極難動態修補，NSA 特別強調應優先盤點並以抗量子簽章取代，避免日後付出高昂的硬體汰換成本。
5. **移除舊版弱加密套件並落實密碼敏捷性（Crypto-Agility）**  
   透過軟體與系統組態更新停用不合規的舊版加密套件，同時設計具備「密碼敏捷性」的系統架構，以便未來能快速因應新威脅切換演算法。
6. **將 PQC 納入採購與供應鏈合約**  
   在所有新硬體、軟體、雲端服務與供應商合約中，明確訂定符合 NIST PQC / CNSA 2.0 規格的強制要求。

---

## 六、參考資訊來源

### 美國政府與標準機構
- **NSA 新聞稿**：[NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- **NSA 資安建議原文（PDF）**：[Immediate Actions to Push Toward Post-Quantum (CSA)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- **CISA 聯合聲明**：[Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- **白宮 ONCD 官方聲明（PDF）**：[White House Encryption Statement (2026/12)](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)
- **NIST 2026/12/03 聲明**：[NIST Statement on Implications of Recent Research on Cryptographic Security](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
- **NIST IR 8547 正式文件**：[NIST IR 8547: Transition to Post-Quantum Cryptography Standards (PDF)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)（[CSRC 官方頁面](https://csrc.nist.gov/pubs/ir/8547/final)）

### AI 與科技企業官方聲明及技術研究
- **OpenAI 聯合聲明**：[Joint Statement on Post-Quantum Cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- **Anthropic 聯合聲明**：[Joint Statement on Post-Quantum Cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
- **Google 官方聲明**：[Google Post-Quantum Cryptography Statement](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/)
- **Anthropic 11/30 論文與 Lean 4 形式化證明**：[anthropics/formal-math (GitHub)](https://github.com/anthropics/formal-math)
- **Cloudflare 加速計畫公告**：[Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)
- **Cloudflare 技術評估**：[Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)
- **PQShield 技術解析**：[Did Anthropic break PQC? No, far from it, and here is why](https://pqshield.com/publications/did-anthropic-break-pqc-no-far-from-it-and-here-is-why/)

### 國際資安機構回應
- **英國 NCSC（針對近期 PQC 研究）**：[NCSC statement on recent post-quantum cryptography research](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
- **英國 NCSC（加速轉移建議）**：[NCSC advises urgent action on migration to post-quantum cryptography](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)
- **德國 BSI 新聞稿**：[BSI: Umstieg auf quantensichere Kryptografie (2026/12/03)](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261203_Umstieg_quantensichere_Kryptografie.html)

### 媒體報導與彙整
- **The Guardian**：[Microsoft, Google, Apple, Anthropic and OpenAI joint statement urge to switch to advanced encryption](https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption)
- **The Washington Post**：[Tech giants issue urgent warning over encryption security](https://www.washingtonpost.com/technology/2026/12/03/tech-giants-issue-urgent-warning-over-encryption-security/)
- **CNN**：[Encryption threat & post-quantum computing](https://www.cnn.com/2026/12/03/business/encryption-threat-post-quantum-computing-intl)
- **The Record**：[CISA, ONCD, NSA cryptography warnings and quantum-resistance guidance](https://therecord.media/cisa-oncd-nsa-cryptography-warnings-quantum-resistance-guidance)
- **NYT / FT 相關報導摘要**：[NSA asked OpenAI and Anthropic to pause cryptography research (MLQ.ai)](https://mlq.ai/news/nsa-asked-openai-and-anthropic-to-pause-cryptography-research-nyt-reports/)、[OpenAI & Anthropic findings and RSA-2048 status (CryptoBriefing)](https://cryptobriefing.com/openai-anthropic-rsa-2048-encryption-secure/)

---

## 七、白話總結：為什麼會有公告？為什麼會有問題？為什麼現在要行動？

### 1. 為什麼會有這個公告？
過去業界普遍認為，傳統加密被破解是「等大型量子電腦做出來（約 2030 年代中期以後）」才需要擔心的事。但近期 **OpenAI 與 Anthropic 等前沿 AI 實驗室向美國政府私下揭露**，新一代 AI 模型在數學推導與密碼分析上取得了超乎預期的進展。雖然現行主流加密（如 RSA-2048）**還沒被直接破解**，但這讓美國政府（NSA、CISA、ONCD）與科技巨頭意識到「安全緩衝期正在快速縮水」，因此罕見聯手發出緊急提醒，要求各界提前啟動防禦。

### 2. 現行加密為什麼會有問題？
目前網際網路上的安全連線（HTTPS、VPN、網銀交易、數位簽章等）大多依賴 **RSA** 與 **ECC（橢圓曲線）** 這類傳統公鑰加密，它們靠的是「大質數因數分解、離散對數等數學題，傳統電腦得算上億年才解得開」。現在面臨雙重夾擊：
- **量子電腦的結構性威脅**：量子電腦（搭配 Shor 演算法）天生擅長破解這類數學題，一旦硬體成熟，傳統公鑰加密將直接失效。
- **AI 加速演算法突破**：AI 正在大幅加快人類發現新數學解法與優化攻擊演算法的速度，這可能讓破解所需的硬體門檻下降、時間點提前，使原本安全的演算法壽命變得難以預測。

### 3. 為什麼現在就要開始行動？（不能等真的被破解再換嗎？）
- **「先竊取、後解密」（HNDL）現在就在發生**：攻擊者今天就能攔截並儲存你的加密通訊，等幾年後技術成熟再一次解開。只要資料需要保密超過數年（如商業機密、金融紀錄、個資、國安資訊），**拖到未來才換加密就已經來不及了**。
- **系統全面更換需要數年時間**：加密技術深植於伺服器、憑證、第三方套件，甚至寫死在設備裡的**硬體信任根與韌體**。企業從「盤點哪裡用到舊加密」到「全部替換完成」往往耗時多年，臨時抱佛腳必然措手不及。
- **法規與網路生態系已提前收緊**：美國聯邦新採購案自 **2027 年**起強制要求支援 PQC、Cloudflare 將全網升級提前至 **2027 年**、NIST 也預告將縮短傳統加密的汰換期限。現在先做好盤點、升級至 TLS 1.3 並導入混合加密，才能以最低成本平順過渡。

### 4. 白話圖解：什麼是非對稱加密？機密傳遞如何依賴它？（破口在哪裡）
非對稱加密其實不是「電腦專用術語」，而是一個很直覺的**密碼學（鎖與鑰匙）概念**。要看懂為什麼要升級，先分清楚生活裡兩種不同的上鎖方式：

- **對稱加密（同一把鑰匙開與關）**：就像家裡的大門或保險箱，**上鎖和開鎖用同一把鑰匙**。優點是非常堅固、使用方便；但有個致命麻煩——如果想寄機密文件給遠方的朋友，**你該怎麼先把鑰匙安全交給對方？**如果直接寄鑰匙，半路被郵差偷偷複製一把，之後所有機密都會被看光。
- **非對稱加密（把「鎖上」和「打開」拆開）**：就像一組特殊的**「公開掛鎖」＋「唯一私密鑰匙」**。
  - **公開掛鎖（公鑰）**：可以無限複製、隨便發給任何人；**任何人都能拿它把盒子扣起來鎖住，但一旦扣上，連自己也打不開**。
  - **私密鑰匙（私鑰）**：只留在主人自己身上，絕不交給任何人；**全世界只有這把鑰匙能打開那款掛鎖**。

在真實世界（不論是實體信件還是現代通訊）中，為了兼顧「安全」與「效率」，人們會把這兩種鎖搭配使用，完整流程分成這 **3 個步驟**：

> **一句話先看懂完整分工：非對稱（① 驗身分 ＋ ② 產出對稱鑰匙） ➔ 對稱（③ 傳送大量資料）**
> 1. **非對稱加密**：**驗證身分**（確認對方真的是本人）
> 2. **非對稱加密**：**安全交接／隔空算出「同一把對稱鑰匙」**（讓雙方手上都有這把鑰匙，郵差卻拿不到）
> 3. **對稱加密**：**拿著這把對稱鑰匙，高速加密傳輸所有資料**

想像**小明**要透過一個**不值得信任的郵差**，把一大批機密文件寄給遠方的**小美**：
![為什麼要升級 PQC？用「掛鎖與保險箱」一次看懂](/images/pqc-encryption-analogy.png)

```mermaid
sequenceDiagram
    autonumber
    participant A as 寄件人（小明）
    participant M as 路上的郵差（偷窺者）
    participant B as 收件人（小美）

    Note over A,B: 前提：小美在自己家造好「公開掛鎖（公鑰）」與「私密鑰匙（私鑰）」，私鑰永遠不出門

    Note over A,B: 第一步：確認掛鎖真的是小美本人發的（非對稱加密：驗證身分）
    B->>A: 用私鑰蓋上獨一無二的專屬印記，寄出自己的「公開掛鎖」
    A->>A: 用公開掛鎖核對印記，確認對方確實是小美本人

    Note over A,B: 第二步：現場產出「保險箱鑰匙」並安全交接（非對稱加密：交接對稱鑰匙）
    A->>A: 小明當下隨機現造一把「臨時保險箱鑰匙」（並不是藏在公鑰裡）
    A->>B: 把這把臨時鑰匙放進小盒，扣上小美的公開掛鎖寄出
    M-->>M: 郵差現在打不開，但把這個小盒子偷複製一份藏起來
    B->>B: 小美用自己身上唯一的私鑰打開小盒，取出同一把保險箱鑰匙

    Note over A,B: 第三步：雙方各自持有「同一把保險箱鑰匙」，開始對稱加密與解密
    A->>A: 【加密】小明把原始文件放進大保險箱，用這把鑰匙鎖上
    A->>B: 寄出「鎖住的大保險箱」
    M-->>M: 郵差沒鑰匙打不開，把整個鎖住的大保險箱偷複製一份藏起來
    B->>B: 【解密】小美用自己手上「同一把鑰匙」打開保險箱，讀出原始文件
    B->>A: 小美回信也用「同一把鑰匙」鎖上寄回，小明再用「同一把鑰匙」打開

    Note over M: 幾年後的破口（先偷藏、以後再撬開）
    M-->>M: 未來靠量子電腦與 AI 看穿第二步的舊掛鎖 → 拿到裡面的保險箱鑰匙 → 打開當年藏起來的所有大保險箱
```

**第三步細節補充：小明和小美如何進行「對稱加密與解密」？**

經過第二步的交接後，**小明手上有一把保險箱鑰匙，小美手上也有一模一樣的同一把鑰匙**（全世界只有他們兩人有）。之後雙方來回傳遞的所有機密文件，都會透過以下四個動作完成：
![對稱加密與解密怎麼運作？用「同一把鑰匙」一次看懂](/images/pqc-symmetric-encryption.png)

```mermaid
flowchart LR
    P1["原始機密文件（明文）"] --> E["小明用『保險箱鑰匙』上鎖（加密）"]
    E --> C["鎖住的保險箱（密文／郵差打不開也看不懂）"]
    C --> D["小美用『同一把鑰匙』開鎖（解密）"]
    D --> P2["讀出原始機密文件（明文）"]
```

- **為什麼叫做「對稱」？** 因為**鎖上（加密）**和**打開（解密）**使用的是**完全相同的同一把鑰匙**（就像同一本專屬密碼本，照規則把字打亂叫加密、照同一套規則反推還原叫解密）。
- **小明寄給小美**：小明用這把鑰匙把文件鎖進保險箱（加密）寄出；小美收到後，用自己手上的同一把鑰匙開鎖（解密）閱讀。
- **小美回信給小明**：做法完全對稱——小美用同一把鑰匙把回信鎖起來（加密）寄回；小明收到後，再用同一把鑰匙打開（解密）閱讀。
- **郵差看到了什麼？** 因為郵差沒有這把鑰匙，半路看到的全是打不開的堅固保險箱（看不懂的亂碼），當下無法窺探內容，只能先偷偷複製藏起來，賭未來能從「第二步的舊掛鎖」下手偷到鑰匙。

**快速釐清 4 個最容易混淆的觀念：**
1. **公鑰與私鑰到底誰鎖、誰開？私鑰要交給對方嗎？**  
   **私鑰是在自己家造出來的，永遠不出門、絕不交給對方**；公鑰和私鑰都只是「工具」，裡面沒有藏著對稱鑰匙或文件。兩者的使用方向依目的不同：

   | 目的 | 誰來「上鎖 / 蓋章」？ | 誰來「解開 / 驗證」？ | 生活比喻 |
   | :--- | :--- | :--- | :--- |
   | **保密（交接鑰匙／機密）** | **公鑰**（任何人都能鎖） | **私鑰**（只有主人能解開） | 路邊郵筒：人人都能投信（公鑰），只有主人有鑰匙（私鑰）能開箱 |
   | **驗身分（防冒充簽章）** | **私鑰**（只有主人能簽） | **公鑰**（任何人都能核對） | 專屬印章＋驗鈔機：只有本人能蓋章（私鑰），誰都能驗真偽（公鑰） |

2. **對稱鑰匙是怎麼產出來的？**  
   對稱鑰匙**不是放在公鑰裡**，而是每次通訊時**臨時現造**、用完即丟的。主要有兩種方式：一是小明現場隨機產生原始秘密，用小美的公鑰鎖住寄過去（新一代 PQC `ML-KEM` 即採此封裝機制）；二是雙方隔空各自混入自己的秘密材料（像「混顏料」一樣，公開底色＋各自秘密色互換後再混合），各自算出同一份秘密。最後兩邊再一起透過同一套公開攪拌公式，洗出長度整齊的最終對稱鑰匙。
3. **為什麼要「非對稱＋對稱」混著用，不乾脆全部只用一種？**  
   - **全部只用對稱加密**：素未謀面時，無法在不被偷看的前提下交接第一把鑰匙（除非派人親自見面），且無法證明是誰簽的名。
   - **全部只用非對稱加密**：運算慢數百至上千倍、體積龐大，根本載不動影片或大量資料。
   - **黃金分工**：**非對稱（① 驗身分 ＋ ② 產出對稱鑰匙） ➔ 對稱（③ 高速加密傳輸所有資料）**。
4. **為什麼對稱加密（`AES-256`）連量子電腦都解不開？**  
   非對稱加密為了讓公鑰能公開，必須保留具規律的數學結構，讓量子電腦的 **Shor 演算法**可以抄捷徑直接看穿；對稱加密則刻意消滅所有規律，把資料攪成完全隨機的亂碼，量子電腦沒有捷徑可走，只能靠 **Grover 演算法**硬試（頂多把有效強度開根號砍半）。`AES-256` 砍半後依然剩下約 $2^{128}$ 種組合，是實務上試不完的天文數字。

**這套機制到底哪裡出問題？**
1. **過去為什麼安全？**  
   因為舊型「公開掛鎖」的鎖芯設計極其複雜，只看掛鎖本身，靠現有工具要花上億年才仿造得出小美身上那把私密鑰匙，所以郵差拿它毫無辦法。
2. **現在為什麼拉警報？**  
   **量子電腦**天生擅長破解舊型掛鎖的結構，而最新的 **AI 進展**就像讓造鎖／開鎖研究大幅提速，使得「看穿舊掛鎖構造、直接仿造出私密鑰匙」的時間比原本想像得更近。
3. **為什麼「保險箱本身很堅固」卻還是不安全？**  
   第三步用來裝大量文件的「大保險箱」（對稱加密）本身確實連量子電腦都很難硬撬開。但**只要郵差今天先把「第二步裝鑰匙的小盒子」和「第三步的大保險箱」全部偷複製一份藏起來**，等未來工具能撬開當年那顆舊掛鎖、取出裡面的保險箱鑰匙，過去藏起來的所有大保險箱就會瞬間全部曝光——這就是所謂的**「先竊取、後解密」**。
4. **升級成 PQC（後量子密碼）白話來說在做什麼？**  
   就是趕快把**「第二步用的舊型掛鎖」換成連未來量子電腦也看穿不了的新型掛鎖**，讓郵差就算今天把所有東西複製藏起來，未來也永遠偷不到裡面的保險箱鑰匙；接著再把**「第一步防冒充的專屬印記」**也一起升級。

---

## 八、常見疑問（開發與維運實務 FAQ）

### 1. PQC 是什麼？和 DSA、RSA-1024/2048 還有 Ed25519 的差異是什麼？
**PQC（Post-Quantum Cryptography，後量子密碼學／抗量子密碼）**，是指**執行在現有一般電腦上（不需要量子電腦）**，但就連**未來大型量子電腦也難以破解**的新一代公鑰密碼演算法。

**核心差異在於「底層數學難題是否怕量子電腦」：**
- **RSA-1024 / RSA-2048** 靠的是「大質數因數分解」，**DSA** 靠的是「有限體離散對數」，**Ed25519** 靠的是「橢圓曲線離散對數（ECC）」。這些傳統公鑰演算法，在未來量子電腦搭配 **Shor 演算法**面前都會直接失效。
- **PQC（如 NIST 標準化的 `ML-KEM`、`ML-DSA`、`SLH-DSA`）** 改採「格密碼（Lattice）」或「雜湊（Hash）」等目前沒有已知高效量子解法的數學難題，因此能同時抵抗傳統電腦與量子電腦攻擊。

| 演算法 | 底層數學難題 | 傳統電腦安全性 | 抗量子能力 | 特色與常見用途 |
| :--- | :--- | :--- | :--- | :--- |
| **DSA** | 有限體離散對數 | ❌ 已淘汰（應立即停用） | ❌ 無 | 早期 SSH 簽章（`ssh-dss`）；長度常僅 1024-bit 且對亂數極敏感，NIST 與 OpenSSH 皆已移除／棄用 |
| **RSA-1024** | 大整數質因數分解 | ❌ 已不安全（應立即淘汰） | ❌ 無 | 過時演算法，現今算力已具破解風險 |
| **RSA-2048** | 大整數質因數分解 | ✅ 目前仍安全（安全期縮短） | ❌ 無 | 傳統 HTTPS 憑證、SSH、簽章；金鑰較大、運算較慢 |
| **Ed25519** | 橢圓曲線離散對數（Curve25519） | ✅ 安全性高 | ❌ 無 | 現代 SSH 與數位簽章主流；速度極快、金鑰僅 32 bytes |
| **PQC（ML-KEM / ML-DSA）** | 格問題（Module-LWE / SIS） | ✅ 安全 | ✅ 具備抗量子能力 | 新一代金鑰交換與簽章；**缺點是金鑰與簽章體積明顯較大**（約數百至數千 bytes） |

> **實務補充（為何現在常採用「混合模式 Hybrid」）**：  
> 由於 `Ed25519` / `X25519` 經過長期實戰考驗，而 PQC 演算法相對年輕，目前 TLS 與 OpenSSH 普遍採用**混合模式**（例如 `X25519MLKEM768`、`ssh-mldsa44-ed25519`），同時疊加傳統與 PQC 兩層保護——只要其中一層沒被攻破，通訊就依然安全。

### 2. 使用 Cloudflare / AWS / GCP 等雲端服務會有影響嗎？
**短期內不會導致服務中斷，且主流雲端與 CDN 大廠在「邊緣端傳輸加密」大多已替用戶提前部署，但你仍須處理自己掌控的設定與源站。**
- **Cloudflare**：瀏覽器到 Cloudflare 邊緣節點已有超過 70% 人類流量預設啟用混合後量子金鑰交換（`X25519MLKEM768`），並預計 2027 年全網完成後量子化。但 **「Cloudflare 到你的後端源站（Origin）」這段連線**，需要你自行升級後端伺服器與 TLS 設定。
- **AWS**：CloudFront 預設已支援對使用者的混合 ML-KEM；但 **ALB、NLB、API Gateway** 依「共同責任模型」，多數需使用者**手動切換至支援 PQ 的 TLS Security Policy**（AWS KMS 與 Secrets Manager 亦已支援 ML-KEM）。
- **GCP**：核心 API 與各類 Load Balancer 已逐步預設啟用 TLS 1.3 + `X25519MLKEM768`（可暫時選擇延後至 2027 年底，之後將強制啟用）。
- **維運注意**：升級後 PQC TLS Handshake 封包會變大（可能超過單一 TCP MTU），需留意舊型企業防火牆、WAF、Proxy 或老舊客戶端是否出現相容性／斷線問題。

### 3. 是不是所有用 OpenSSH 建立的 Key 都需要替換掉？
**現在不需要立刻全部刪除重產，但應該立刻升級 OpenSSH 版本，並規劃中長期輪換舊型金鑰。**
SSH 安全分為兩層，急迫度不同：
- **連線加密（金鑰交換 KEX）——最急迫，升級軟體即可防禦**：新版 OpenSSH（9.9+ 支援 `mlkem768x25519-sha256`，9.0+ 亦有 `sntrup761x25519-sha512`）已**預設啟用混合後量子金鑰交換**，可直接防範「先竊取、後解密（HNDL）」。只要把伺服器與本機的 OpenSSH 更新到最新版即可（可用 `ssh -Q kex | grep -E "mlkem|sntrup"` 檢查，並留意 `ssh_config` / `sshd_config` 是否覆寫了預設 KEX 導致跳出未啟用 PQC 的警告）。
- **身分驗證（你的 SSH User Key / Host Key，例如 Ed25519、RSA）——目前無立即破解風險**：這類金鑰用於「連線當下的身分簽章驗證」，不受「先竊取、後解密」影響（攻擊者無法靠錄下的歷史流量事後登入你的主機）。
- **建議做法**：
  1. 若仍在使用過時的 `DSA` 或 `RSA-1024/2048`，建議先改用 `Ed25519`。
  2. 針對高權限帳號與長期主機金鑰，規劃在團隊與伺服器全面升級至支援 `ML-DSA` 混合簽章（如 `ssh-mldsa44-ed25519`）的 OpenSSH 版本後逐步輪換。

### 4. TLS 需要升級嗎？
**需要，而且是目前最優先、效益最高的一步。**
- **為何優先**：標準化的混合後量子金鑰交換（`X25519MLKEM768`）建立在 **TLS 1.3** 上；仍停留在 TLS 1.2 以下的服務無法使用標準混合 PQC 金鑰交換，會持續暴露在「先竊取、後解密」風險中。
- **建議做法**：
  - 確保網站、API、反向代理（Nginx / Envoy / HAProxy / Caddy）與內部服務全面啟用並優先使用 **TLS 1.3**。
  - 更新底層密碼函式庫（如 **OpenSSL 3.5+**、BoringSSL、Go 1.24+ 等）並開啟混合 `X25519MLKEM768`。
  - 汰除 TLS 1.0 / 1.1 與老舊弱加密套件。

### 5. HTTPS（HTTP）憑證是不是需要重新產生？
**目前不需要立刻手動重簽，但未來 1～2 年內會陸續過渡到 PQC 憑證；只要做好自動化即可無痛切換。**
- **原因**：防範「先竊取、後解密」靠的是 TLS 金鑰交換（ML-KEM），與憑證本身的簽章（RSA / ECDSA）是分開的。網站憑證屬於「即時身分驗證」，目前尚未面臨實戰偽造威脅；且公開 CA 與瀏覽器生態系正處於導入 PQC 憑證（`ML-DSA` 或 **Merkle Tree Certificates, MTC**）的過渡期（例如 Cloudflare 預計 2027 年初開始核發首批 PQC 憑證）。
- **建議做法**：
  - **全面導入自動化憑證管理**（如 ACME / Let's Encrypt / 雲端託管憑證），未來 CA 正式支援 PQC 憑證時即可自動輪換。
  - 若組織內部有**自建私有 CA（Private PKI）**或簽發 5～10 年長效憑證（例如企業內網、IoT 設備），現在就需要規劃 CA 升級與縮短憑證效期。

### 6. App 開發（iOS / Android / 跨平台）會有什麼影響？
App 因受限於使用者更新版本的速度，比網站更難臨時補救，開發團隊應優先檢查以下 5 件事：
1. **Certificate Pinning（憑證／公鑰綁定）——最大地雷**：如果 App 寫死了特定 RSA/ECDSA 憑證或公鑰，未來後端或 CDN（如 Cloudflare、AWS、GCP）切換成 PQC 憑證或短效憑證時，**舊版 App 會直接連線失敗**。應盡早改為動態更新機制、保留備援金鑰，或重新評估是否移除硬編碼 Pinning。
2. **優先使用系統原生網路堆疊**：iOS（`URLSession` / `Network.framework`）與 Android（Conscrypt / BoringSSL）會隨作業系統更新自動支援 TLS 1.3 + 混合 ML-KEM。若 App 自行打包了老舊版 OpenSSL 或自訂網路層，需排程升級。
3. **測試較大的 TLS Handshake 封包**：混合 PQC 金鑰交換會使 `ClientHello` 封包明顯變大（超過 1KB），建議在行動網路、高延遲環境及企業代理伺服器環境下提早測試相容性與連線延遲。
4. **盤點 App 內部的自訂加解密與簽章**：
   - **對稱加密與雜湊（如 `AES-256`、`SHA-256/384/512`）**：本機資料加密目前仍安全，**不需急著改寫**。
   - **非對稱加密／端對端加密（E2EE）與離線驗簽**：若 App 用 RSA/ECC 保護長期機密（如聊天室 E2EE、醫療或金融離線資料），應開始評估混合 PQC 套件；JWT 等短期 Token 驗簽則建議做好**密碼敏捷性（Crypto-Agility）**設計，避免把單一演算法寫死。
5. **硬體／IoT 配對與韌體更新**：若 App 負責驗證硬體裝置身分或推送韌體，需與硬體團隊同步規劃抗量子簽章相容性。

### 7. 地端環境（On-Premise）與網路硬體設備（防火牆、VPN、Wi-Fi Router、Load Balancer、HSM、IoT）會有什麼影響？
相較於雲端平台多數會由廠商在邊緣端自動升級，**地端機房與硬體設備因為汰換週期長、韌體更新受限，往往是企業導入 PQC 最花時間也最容易踩雷的區塊**：

1. **防火牆（NGFW）、WAF、Proxy 與硬體 Load Balancer（最大即時相容性風險）**：
   - **封包變大導致斷線**：混合後量子金鑰交換（`X25519MLKEM768`）會讓 TLS `ClientHello` 超過 1.2 KB、拆分成多個 TCP 封包。許多老舊防火牆、深度封包檢測（DPI）或 SSL 解密代理設備因假設握手只在單一封包內，容易誤判異常直接斷線。
   - **設備升級責任在自己**：像 F5、NetScaler、A10 或地端 Nginx / HAProxy / Envoy，需自行向原廠確認支援 PQ-TLS 的版本並評估升級後的 CPU 效能開銷。
2. **企業 VPN 與跨點專線（IPsec / IKEv2、SSL VPN、WireGuard）**：
   - 總部、分公司與雲端之間的 Site-to-Site VPN 及員工遠端連線是「先竊取、後解密」的高價值目標。
   - 須清查 VPN 設備是否支援 **IKEv2 混合後量子金鑰交換（RFC 9370）** 或 **後量子預共享金鑰 PPK（RFC 8784）**（WireGuard 亦可先透過設定額外的 PSK 作為抗量子過渡緩衝）。
3. **網通與無線網路設備（Wi-Fi Router、企業 AP、交換器 Switch）**：
   - **一般家用／小型辦公室 Wi-Fi Router**：單純做網路轉發與 NAT 的路由器**不會阻擋**終端裝置的 PQC 流量（除非開啟了老舊的深度封包過濾或 SSL 檢測功能）；傳輸層只要瀏覽器／App 自身啟用 HTTPS（PQ-TLS）即可獲得保護。Wi-Fi 本身的無線加密（WPA2/WPA3）資料段亦為對稱加密（AES），短期無須恐慌更換。
   - **企業無線網路（WPA2/WPA3-Enterprise、802.1X / EAP-TLS / RADIUS）**：企業 Wi-Fi 登入若仰賴內部憑證與 RADIUS 伺服器（如 FreeRADIUS、Windows NPS、Cisco ISE），則涉及 TLS 握手與私有 CA，未來需納入 TLS 1.3 與 PQC 憑證升級排程。
   - **設備管理介面與韌體簽章**：Router、Switch、企業 AP 服役期長，需留意其管理通道（HTTPS / SSH / SNMPv3）安全性，並在新採購世代逐步要求原廠支援抗量子韌體簽章驗證（Secure Boot）。
4. **HSM（硬體安全模組）、TPM 與硬體信任根（汰換週期最長）**：
   - 企業自建 CA、簽章伺服器與金融系統常用的 HSM，以及伺服器主板的 TPM／BMC 韌體驗證，演算法常綁定在硬體晶片或專用韌體中。
   - **舊世代硬體可能無法單靠軟體更新就支援 `ML-KEM`、`ML-DSA` 或 `LMS`/`XMSS`**，因此 NSA 特別警告必須提早納入硬體汰換預算，並在所有新設備採購規格書中明訂 PQC 支援需求。
5. **地端老舊伺服器、OS 與內網資料庫**：
   - 地端常見跑在舊版 Linux（如已停止維護的 CentOS / 舊版 OpenSSL 1.1.1）或老舊 Windows Server 上的核心系統，無法原生支援 PQC。
   - **務實過渡做法**：短期可先在老舊系統前方架設**支援 PQ-TLS 的新版邊界閘道／反向代理**負責對外加密，同時規劃 OS、資料庫驅動與內網 mTLS 的中長期升級排程。
6. **IoT 與 OT 工控設備（網路攝影機、工廠機台、醫療／門禁設備）**：
   - 嵌入式裝置記憶體小、算力有限，不易直接承載體積較大的 PQC 金鑰與簽章，且服役年限動輒 10 年以上。
   - **對策**：新採購設備優先要求支援抗量子韌體簽章；既有無法升級的舊設備，則透過**內網隔離（VLAN／零信任網段）＋ 支援 PQC 的邊界 VPN／閘道**包覆保護。

---

## 九、常見網路情境對照

把前面「非對稱開場 ➔ 對稱傳資料」的觀念對應到日常最常見的三種網路連線與認證情境，可以清楚看出每一段實際使用的加密機制與升級重點：

### 1. HTTPS（TLS 1.3）連線
- **非對稱加密（開場的「TLS 握手」，僅佔連線前幾十毫秒）**：
  - **驗證網站身分（數位憑證＋簽章）**：伺服器出示數位憑證並以私鑰簽章，讓瀏覽器確認不是假冒網站（現行多為 RSA / ECDSA，未來逐步升級 `ML-DSA` 或 MTC）。
  - **產出對稱鑰匙（金鑰交換）**：瀏覽器與伺服器透過傳統 `ECDHE` 或混合後量子 `X25519MLKEM768`，安全算出這次連線專用的臨時對稱鑰匙。
- **對稱加密（正式資料傳輸，佔 99.9% 流量）**：
  - 握手完成後，所有網頁內容、HTTP Header、Cookie、帳號密碼、表單與 API 回傳資料，**全部改用剛剛算出來的對稱鑰匙進行高速對稱加密**（如 `AES-256-GCM` 或 `ChaCha20-Poly1305`）。
- **關於「HTTPS 憑證」的運作與 PQC 演進補充**：
  - **憑證裡裝什麼？** 憑證就像憑證機構（CA，如 Let's Encrypt、DigiCert）核發的官方身分證，內含「網域名稱與效期」、「**網站的公鑰**」，以及「**CA 用私鑰蓋上的數位簽章**」。
  - **瀏覽器怎麼驗證？（信任鏈）** 作業系統與瀏覽器預先內建了受信任的根 CA（Root CA）公鑰清單。連線時瀏覽器會一路往上核對「網站憑證 → 中繼 CA → 根 CA」的每一層簽章都有效，再驗證網站用自己私鑰對當次握手簽下的名，確認對方確實持有該憑證對應的私鑰（不是盜用別人的憑證）。
  - **為何憑證升級比金鑰交換慢一步？** 憑證只負責「連線當下的身分驗證」，不受「先竊取、後解密」影響；此外，若將整條憑證鏈的所有簽章與公鑰直接換成 `ML-DSA`，體積會從數 KB 暴增至十數 KB 以上而影響連線效能，因此業界（如 Chrome、Cloudflare）正積極推動更輕量的 **Merkle Tree Certificates（MTC）** 架構來落地 PQC 憑證（預計 2027 年起陸續普及）。
- **PQC 升級重點**：最優先啟用 **TLS 1.3 ＋ 混合 `X25519MLKEM768`** 先堵住「先竊取、後解密」破口，同時確保憑證已導入自動化輪換（ACME／託管憑證），以利未來無痛切換 PQC 憑證。

### 2. SSH（OpenSSH）連線
架構與 HTTPS 幾乎相同，差別在於 SSH 多了「雙向驗身分」（驗證主機＋驗證登入者）：
- **非對稱加密（開場的「握手與登入驗證」）**：
  - **驗證主機身分（Host Key）**：伺服器以主機私鑰（如 Ed25519 / RSA）簽章，對照本機 `known_hosts`，防止連到假主機。
  - **產出對稱鑰匙（金鑰交換 KEX）**：新版 OpenSSH（9.9+）預設已啟用混合後量子 `mlkem768x25519-sha256`（9.0+ 為 `sntrup761x25519-sha512`），產出這次連線專用的對稱鑰匙。
  - **驗證使用者身分（User Key）**：你用本機的 SSH 私鑰（如 `~/.ssh/id_ed25519`）簽章回應伺服器挑戰，完成免密碼登入。
- **對稱加密（正式操作與傳檔）**：
  - 登入成功後，你在終端機輸入的每一行指令、看到的畫面輸出，以及 `scp`、`sftp`、`git push` 傳送的所有程式碼與檔案，**全部透過對稱加密傳輸**（如 `chacha20-poly1305` 或 `aes256-gcm`）。
- **PQC 升級重點**：立即**更新伺服器與本機的 OpenSSH 版本**以啟用預設混合 PQC 金鑰交換；中長期再汰換舊型 `RSA`/`DSA` 金鑰並規劃過渡至 `ML-DSA` 混合簽章金鑰。

### 3. 一般服務使用 API Key 認證（例如 `Authorization: Bearer <API_KEY>` 或 `X-API-Key`）
- **API Key 本身不是非對稱加密，也不是加密演算法**：它本質上只是一串高強度的**隨機通行證字串（類似密碼）**，隨 HTTP 請求送給伺服器比對（或驗證雜湊值）來確認呼叫者身分。
- **在 PQC 時代的真正風險在哪裡？**
  - **風險來自「外層的 HTTPS（TLS）連線」**：因為 API Key 放在 HTTP Header 中傳送，若外層 TLS 仍使用傳統非對稱金鑰交換，攻擊者今天偷錄整段 API 流量，未來解開外層 TLS 的對稱鑰匙後，**就能直接看到你傳送的 API Key**。如果這把 API Key 是**「永不過期的長期靜態金鑰」**，幾年後被解出來時甚至仍能直接拿來呼叫你的服務！
  - **若改採 HMAC 簽章認證（如 AWS SigV4、金流 Webhook 常用的 `HMAC-SHA256`）**：屬於對稱式雜湊驗證，本身不含弱非對稱結構；只要 Secret Key 夠長（256-bit 以上）且使用 `SHA-256 / SHA-384 / SHA-512`，即具備良好抗量子能力。
  - **若改採非對稱 JWT / OAuth Token（如 `RS256` / `ES256`）**：簽章驗證屬於非對稱加密，短期內不受「先竊取、後解密」影響（Token 本身效期短），但中長期須預留演算法切換彈性（密碼敏捷性）。
- **實務防護建議**：
  1. 確保 API 呼叫端與伺服器端全面啟用 **TLS 1.3 ＋ 混合 PQC（`X25519MLKEM768`）** 保護傳輸通道。
  2. **避免使用永不過期的長期靜態 API Key**，導入定期輪換（Key Rotation）或改用短效 Token，讓歷史流量即使未來遭解密也無法再利用過期憑證。
  3. 確保 API Key 具備足夠隨機長度（至少 256-bit），後端僅儲存其雜湊值。

### 4. App 開發中的 CA 憑證驗證（iOS / Android）
App 的連線底層同樣走 HTTPS（TLS），但因為 App 無法像網頁一樣隨時強制所有用戶同步更新，**CA 憑證與信任鏈的管理在 PQC 過渡期特別容易踩雷**：
- **預設模式（交給作業系統 Trust Store）—— 最省心**：
  - 使用 iOS 原生 `URLSession` 或 Android 原生網路堆疊（Conscrypt）時，App 會自動信任手機作業系統內建的 Root CA 清單。未來蘋果與 Google 隨系統更新納入新的 PQC Root CA 與 `X25519MLKEM768`／MTC 支援時，App 可近乎無痛過渡。
- **App 開發最須注意的 3 個 CA 憑證地雷**：
  1. **Certificate / Public Key Pinning（憑證／公鑰綁定）—— 斷網高風險**：  
     若 App 為了防中間人抓包而在程式碼中寫死特定憑證或 RSA／ECDSA 公鑰雜湊，當後端或 CDN（Cloudflare / AWS / GCP）日後切換成 **PQC 憑證（`ML-DSA` / MTC）** 或縮短憑證效期時，**舊版 App 會直接連線失敗**。建議重新評估是否改用 **Certificate Transparency（CT）**，或至少保留多組備援 Pin 與遠端更新／強制更新機制。
  2. **App 內建企業私有 CA（Private CA / mTLS）**：  
     企業內網或 IoT App 常透過 Android `network_security_config.xml` 或 iOS `URLSessionDelegate` 內嵌自家私有 Root CA。這類私有 CA **不會隨系統更新**，未來從傳統 RSA 升級至 PQC CA 時，必須採取**雙軌過渡**（先發布同時信任「舊 CA ＋ 新 PQC CA」的 App，待舊版淘汰後再切換伺服器憑證）。
  3. **跨平台框架／第三方 SDK 自帶 CA Bundle 與 TLS 引擎**：  
     部分跨平台框架（如自訂 C/C++ 網路層、Unity、老舊打包版 OpenSSL / `libcurl` / `cacert.pem`）不採用系統 Trust Store，也不會自動獲得 PQC 能力；開發團隊需盤點並定期更新內嵌的 TLS 函式庫與憑證包。

### 常見情境總覽對照表

| 情境 | 非對稱加密負責什麼？（PQC 升級主角） | 對稱加密負責什麼？（`AES-256` 仍安全） | 最優先行動 |
| :--- | :--- | :--- | :--- |
| **HTTPS（TLS）** | 驗證網站憑證（信任鏈）、產出本次連線的對稱鑰匙 | 加密所有網頁、Header、表單、API 內容與檔案 | 升級 **TLS 1.3 ＋ 混合 `X25519MLKEM768`**，憑證自動化輪換 |
| **SSH 連線** | 驗證主機與使用者身分、產出本次連線的對稱鑰匙 | 加密所有終端機指令、輸出與 `scp`/`git` 資料 | 升級 **OpenSSH** 啟用預設混合 PQC 金鑰交換 |
| **API Key 認證** | 本身非加密演算法，但完全仰賴外層 HTTPS（TLS）防止被偷錄 | 外層由 TLS 對稱加密保護；若搭配 HMAC 簽章則本身即屬抗量子對稱機制 | 保護外層通道（**PQ-TLS**）＋ **定期輪換／縮短 API Key 效期** |
| **App 開發（CA 憑證）** | 依系統 Trust Store 或自訂 CA／Pinning 驗證伺服器憑證鏈 | 驗證通過後，所有 App API 流量由 TLS 對稱加密保護 | 盤點並處理 **Certificate Pinning**、私有 CA 雙軌升級與內嵌 TLS 函式庫 |

