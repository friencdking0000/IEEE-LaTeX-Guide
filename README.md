# IEEE LaTeX 論文格式教學：從官方模板到客製化報告

> A hands-on guide to IEEE LaTeX paper formatting — from the official template to a fully customized Chinese technical report.

---

## 這個 Repo 是什麼？

這是一份**完整的 IEEE LaTeX 格式教學**，透過「官方原版模板」和「我們的客製化版本」的逐項對照，讓你快速理解：

1. IEEE 論文的標準格式長什麼樣
2. 每個 LaTeX 指令的作用是什麼
3. 如果你有特殊需求（中文、目錄、圖表），該怎麼改

**適合對象：** 第一次寫 IEEE 格式論文的學生、需要製作技術報告的工程師

---

## 資料夾結構

```
ieee-latex-guide/
│
├── README.md                         ← 你正在讀的這份教學
│
├── 01_original/                      ← IEEE 官方模板（不要動它）
│   ├── conference_101719.tex         ←   原版 LaTeX 原始碼
│   ├── conference_101719.pdf         ←   原版編譯結果
│   ├── IEEEtran.cls                  ←   IEEE 文件類別檔
│   └── fig1.png                      ←   範例圖片
│
├── 02_customized/                    ← 我們的客製化版本
│   ├── paper.tex                     ←   客製化 LaTeX 原始碼
│   ├── paper.pdf                     ←   客製化編譯結果
│   └── diagrams/                     ←   Mermaid 生成的圖表
│
└── 03_comparison/                    ← 逐項比較說明
    └── COMPARISON.md                 ←   詳細差異對照表
```

---

## 快速開始

### 環境需求

| 軟體 | 用途 | 安裝方式 |
|------|------|---------|
| MiKTeX 或 TeX Live | LaTeX 編譯器 | `winget install MiKTeX.MiKTeX` |
| XeLaTeX | 支援中文的編譯器 | MiKTeX 內建 |
| xeCJK 套件 | 中文字體支援 | MiKTeX 自動安裝 |

### 編譯原版模板

```bash
cd 01_original
pdflatex conference_101719.tex
```

### 編譯客製化版本

```bash
cd 02_customized
xelatex paper.tex
xelatex paper.tex    # 跑兩次讓交叉引用正確
```

> **注意：** 客製化版本必須用 `xelatex`，不能用 `pdflatex`，因為需要 Unicode/CJK 中文支援。

---

## IEEE 論文格式速查表

### 標準 IEEE 論文的第一頁長這樣：

```
┌─────────────────────────────────────────────┐
│          Paper Title (24pt, 居中)            │ ← 全大寫或 Title Case
│                                             │
│    Author Name¹, Author Name²  (12pt)       │ ← 居中，上標數字
│    ¹Dept, School, City, Country             │
│    ²Dept, School, City, Country             │
│                                             │
│  Abstract— This paper presents... (9pt)     │ ← 粗體斜體標籤
│  ............................................│    單一段落，不縮排
│  ............................................│    150-250 字
│                                             │
│  Index Terms— Keyword1, Keyword2 (9pt)      │ ← 按字母排序
│─────────────────────┬───────────────────────│
│                     │                       │ ← 從這裡開始雙欄
│  I. INTRODUCTION    │  related work...      │
│                     │                       │
│  A. Background      │  II. SYSTEM DESIGN    │
│  text text text     │                       │
│  text text text     │  A. Architecture      │
│                     │  text text text       │
└─────────────────────┴───────────────────────┘
```

### 標題層級規則

| 層級 | 編號方式 | 格式 | 範例 |
|------|---------|------|------|
| Level I | 羅馬數字 | **居中、全大寫** | `I. INTRODUCTION` |
| Level II | 大寫字母 | *靠左、斜體* | `A. System Architecture` |
| Level III | 阿拉伯數字+) | *靠左、斜體、接內文* | `1) LED Driver Circuit: The circuit...` |

### 參考文獻格式

| 文獻類型 | 格式 | 範例 |
|---------|------|------|
| **期刊** | 作者, "標題," *期刊縮寫*, vol., no., pp., 月 年. | K. Ashton, "That thing," *RFID J.*, vol. 22, no. 7, pp. 97-114, Jun. 2009. |
| **書籍** | 作者, *書名*, 版次. 城市: 出版社, 年. | J. Yiu, *The Definitive Guide*, 3rd ed. Oxford: Newnes, 2020. |
| **會議** | 作者, "標題," in *Proc. 會議名*, 城市, 年, pp. | Y. Chen, "Design of...," in *Proc. Conf.*, 2021, p. 012045. |
| **網頁** | 作者, "標題," 網站, URL (accessed 月 日, 年). | D. George, "MicroPython," url (accessed Apr. 10, 2026). |
| **報告** | 機構, "標題," 機構, 城市, 年. | IDC, "IoT Forecast," IDC, MA, USA, 2023. |
| **標準** | 作者, "標題," 組織, 標準號, 月 年. | Z. Shelby, "CoAP," IETF, RFC 7252, Jun. 2014. |

---

## 原版 vs. 客製化：10 大差異詳解

以下逐項說明我們對 IEEE 官方模板做了哪些修改，以及為什麼要這樣改。

---

### 差異 1：Document Class（文件類別）

**原版：**
```latex
\documentclass[conference]{IEEEtran}
```
- 使用 `conference` 模式
- 預設雙欄排版（整篇都是雙欄）
- 自動處理標題、摘要的格式

**客製化：**
```latex
\documentclass[a4paper, 10pt, conference, onecolumn]{IEEEtran}
```
- 加入 `a4paper`：指定 A4 紙張大小
- 加入 `onecolumn`：第一頁用單欄（放標題 + 摘要 + 目錄）
- 第二頁再用 `\twocolumn` 切換回雙欄

**為什麼要改？**
> 我們的報告需要在第一頁放目錄（Table of Contents），如果用雙欄會太擠。所以第一頁用單欄排版，塞滿標題、摘要、關鍵詞、目錄後，第二頁才開始雙欄正文。

---

### 差異 2：中文語言支援

**原版：** 純英文，不需要任何語言套件。

**客製化：** 加入 5 行程式碼支援中文：
```latex
\usepackage{fontspec}                    % 字體選擇（XeLaTeX 專用）
\usepackage{xeCJK}                       % CJK 中日韓文字支援
\setCJKmainfont{Microsoft JhengHei}      % 設定中文字體（微軟正黑體）
\XeTeXlinebreaklocale "zh"               % 中文斷行規則
\XeTeXlinebreakskip = 0pt plus 1pt       % 允許彈性斷行間距
```

**影響：**
- 編譯器必須從 `pdflatex` 改成 `xelatex`
- 需要系統安裝中文字體（Windows 內建微軟正黑體）

---

### 差異 3：標題區塊

**原版：**
```latex
\title{Conference Paper Title*}

\author{
  \IEEEauthorblockN{1\textsuperscript{st} Given Name Surname}
  \IEEEauthorblockA{\textit{dept. name}\\
    \textit{organization}\\
    City, Country\\
    email}
  \and
  \IEEEauthorblockN{2\textsuperscript{nd} ...}
  ...（最多 6 位作者橫排）
}
```
- 標題大小由 IEEEtran 自動決定
- 支援最多 6 位作者，橫向排列

**客製化：**
```latex
\title{
  \fontsize{24pt}{28pt}\selectfont
  Wi-Fi Multi-Device LED Web Control System\\
  Based on Raspberry Pi Pico 2W\\[6pt]
  {\fontsize{14pt}{18pt}\selectfont
   基於 Raspberry Pi Pico 2W 之 Wi-Fi 多機 LED 網頁控制系統}
}
```
- 英文標題 24pt（符合 IEEE 建議）
- 中文副標題 14pt
- 雙語呈現

---

### 差異 4：摘要與關鍵詞

**原版（自動格式化）：**
```latex
\begin{abstract}
This document is a model and instructions for LaTeX.
\end{abstract}

\begin{IEEEkeywords}
component, formatting, style, styling, insert
\end{IEEEkeywords}
```
- IEEEtran 自動加粗 "Abstract" 標籤
- 摘要放在左欄內（窄）

**客製化（手動排版）：**
```latex
\begin{minipage}{0.92\textwidth}
  \small
  \noindent\textbf{\textit{Abstract}---}\justifying
  本研究旨在設計並實作...

  \noindent\textbf{\textit{Index Terms}---}
  Embedded system, HTTP, ...
\end{minipage}
```
- 用 `minipage` 撐滿整頁寬度
- `\small` 設定 9pt 字級
- `\justifying` 兩端對齊
- 手動加粗斜體 + 長破折號

**為什麼要改？**
> 原版的摘要只佔左欄寬度，中文在窄欄裡換行很醜。改成全寬 minipage 後，中文可以完整排列，不會出現奇怪的斷行。

---

### 差異 5：目錄頁（原版沒有）

**原版：** 標準 IEEE 論文**不包含目錄**。

**客製化：** 為了學校報告需求，加入 IEEE 風格的目錄：

```latex
\noindent\rule{\textwidth}{0.4pt}           % 上方橫線
\begin{center}
  {\large\bfseries TABLE OF CONTENTS}       % 標題
\end{center}

{\small
\begin{tabularx}{\textwidth}{@{}Xr@{\quad}Xr@{}}
  \textbf{I. INTRODUCTION}  & 2  & \textbf{IV. EXPERIMENT}  & 8 \\
  \quad \textit{A. Background} & 2 & \quad \textit{A. Setup} & 8 \\
  ...
\end{tabularx}
}
\noindent\rule{\textwidth}{0.4pt}           % 下方橫線
```

**設計重點：**
- 用 `tabularx` 做雙欄目錄，左右各列出章節
- 上下加細橫線區隔
- Level I 用粗體、Level II 用斜體+縮排
- 放在摘要下方，填滿第一頁空白

---

### 差異 6：頁面佈局策略

**原版：** 全篇雙欄，標題和摘要也在雙欄中。

**客製化：** 第一頁單欄，第二頁起雙欄：

```latex
% 文件宣告為單欄
\documentclass[..., onecolumn]{IEEEtran}

% 第一頁：標題 + 摘要 + 目錄（單欄）
\maketitle
...（摘要、目錄）...

% 第二頁起：切換雙欄
\newpage
\twocolumn
\section{緒論}
```

**技巧：** 使用 `\newpage` + `\twocolumn` 強制從新頁開始雙欄排版。

---

### 差異 7：圖表處理

**原版：**
```latex
\begin{figure}[htbp]                      % 單欄圖片
  \centerline{\includegraphics{fig1.png}}
  \caption{Example of a figure caption.}
\end{figure}
```
- `[htbp]`：讓 LaTeX 自動決定位置
- 圖片只佔單欄寬度

**客製化：**
```latex
\begin{figure*}[ht]                       % 跨雙欄圖片
  \centering
  \includegraphics[width=0.95\textwidth]{diagrams/01_system_arch.png}
  \caption{系統架構圖}
\end{figure*}
```
- `figure*`（加星號）：圖片橫跨兩欄
- 8 張圖全部用 Mermaid 繪製再輸出 PNG

---

### 差異 8：參考文獻格式

**原版（簡化格式）：**
```latex
\bibitem{b1} G. Eason, B. Noble, and I. N. Sneddon,
``On certain integrals...,'' Phil. Trans. Roy. Soc. London,
vol. A247, pp. 529--551, April 1955.
```

**客製化（完整 IEEE 格式）：**
```latex
% 期刊
\bibitem{ashton2009} K. Ashton, ``That `Internet of Things'
thing,'' \textit{RFID J.}, vol.~22, no.~7, pp.~97--114,
Jun. 2009.

% 網頁
\bibitem{micropython2023} D. George, ``MicroPython -- Python
for Microcontrollers,'' MicroPython.org,
\url{https://micropython.org/} (accessed Apr. 10, 2026).

% 書籍
\bibitem{embedded_web2020} J. Yiu, \textit{The Definitive
Guide to ARM Cortex-M Microcontrollers}, 3rd~ed. Oxford,
U.K.: Newnes, 2020.
```

**差異重點：**
- 期刊名稱用**斜體縮寫**（如 `RFID J.` 而非 `RFID Journal`）
- 網頁加 `(accessed 月 日, 年)` 存取日期
- 書籍加出版地點和出版社
- 用 `vol.~22` 的 `~` 防止 vol. 和數字之間斷行

---

### 差異 9：額外 LaTeX 套件

原版只用了 7 個套件，客製化加到 15 個：

```
原版：cite, amsmath, amssymb, amsfonts, algorithmic,
      graphicx, textcomp, xcolor

客製化額外加入：
  fontspec     → 字體選擇（XeLaTeX）
  xeCJK        → 中文支援
  ragged2e     → \justifying 兩端對齊指令
  tabularx     → 彈性寬度表格
  booktabs     → 專業表格橫線（\toprule, \midrule, \bottomrule）
  float        → 圖表位置控制 [H]
  listings     → 程式碼高亮
  caption      → 圖表標題客製化
  multirow     → 表格跨行合併
  hyperref     → 可點擊的超連結
```

---

### 差異 10：編譯方式

| | 原版 | 客製化 |
|---|------|--------|
| **編譯器** | `pdflatex` | `xelatex` |
| **原因** | 純英文，pdflatex 足夠 | 中文需要 Unicode 支援 |
| **編譯次數** | 1 次 | 2 次（交叉引用） |
| **套件管理** | 標準套件 | 需安裝 xeCJK |

```bash
# 原版
pdflatex conference_101719.tex

# 客製化
xelatex paper.tex && xelatex paper.tex
```

---

## 常見問題 FAQ

### Q1: 為什麼我的中文變成方框？
A: 你的系統沒有安裝 `Microsoft JhengHei` 字體。改成你有的中文字體：
```latex
\setCJKmainfont{SimSun}          % 宋體
\setCJKmainfont{KaiTi}           % 楷體
\setCJKmainfont{Noto Sans TC}    % Google Noto（跨平台推薦）
```

### Q2: 為什麼用 pdflatex 編譯失敗？
A: 客製化版本用了 `fontspec` 和 `xeCJK`，這些只支援 `xelatex` 或 `lualatex`。

### Q3: 我不需要中文，可以直接用原版嗎？
A: 可以！`01_original/conference_101719.tex` 就是官方模板，用 `pdflatex` 直接編譯。

### Q4: 圖片為什麼跑到奇怪的位置？
A: LaTeX 的浮動機制會自動調整圖片位置。解法：
```latex
\begin{figure*}[ht]    % [ht] = here, top（盡量放在這裡或頁頂）
\begin{figure*}[!ht]   % [!ht] = 強制優先放在這裡
```

### Q5: 我想加目錄但老師說不需要？
A: 刪除 `TABLE OF CONTENTS` 區塊，在 Introduction 最後加一段論文架構說明：
```latex
\subsection{Paper Organization}
The rest of this paper is organized as follows.
Section II presents the literature review.
Section III describes the system design...
```

### Q6: 怎麼改頁碼起始？
A: 在 `\begin{document}` 後加：
```latex
\setcounter{page}{1}
```

---

## 延伸學習資源

- [IEEE Author Center - Templates](https://www.ieee.org/conferences/publishing/templates.html)
- [Overleaf IEEE Template](https://www.overleaf.com/latex/templates/ieee-conference-template/grfzhhzpwfrc)
- [IEEE Reference Format Guide (Wordvice)](https://blog.wordvice.com.tw/ieee-citation-examples-guidelines/)
- [IEEE 格式教學 (editing.tw)](https://www.editing.tw/blog/ieee-format)
- [IEEEtran HOWTO (PDF)](http://mirrors.ctan.org/macros/latex/contrib/IEEEtran/IEEEtran_HOWTO.pdf)

---

## License

IEEE template files (`IEEEtran.cls`) are subject to the [LPPL License](https://www.latex-project.org/lppl/). Tutorial content is [MIT License](https://opensource.org/licenses/MIT).
