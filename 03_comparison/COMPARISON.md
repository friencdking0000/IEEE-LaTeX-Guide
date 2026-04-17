# IEEE LaTeX 原版 vs. 客製化：逐行對照

> 這份文件用「左右對照」方式，讓你一眼看出原版和客製化的差異。

---

## 文件開頭

### 原版
```latex
\documentclass[conference]{IEEEtran}
\IEEEoverridecommandlockouts
\usepackage{cite}
\usepackage{amsmath,amssymb,amsfonts}
\usepackage{algorithmic}
\usepackage{graphicx}
\usepackage{textcomp}
\usepackage{xcolor}
```

### 客製化
```latex
\documentclass[a4paper, 10pt, conference, onecolumn]{IEEEtran}
                                          ▲ 加了 onecolumn

% ===== 新增：中文支援 =====
\usepackage{fontspec}                     ← 新增
\usepackage{xeCJK}                        ← 新增
\setCJKmainfont{Microsoft JhengHei}       ← 新增

% ===== 新增：排版工具 =====
\usepackage{ragged2e}                     ← 新增（兩端對齊）
\usepackage{tabularx}                     ← 新增（彈性表格）
\usepackage{booktabs}                     ← 新增（專業表格線）
\usepackage{float}                        ← 新增（圖表位置控制）
\usepackage{listings}                     ← 新增（程式碼）
\usepackage{hyperref}                     ← 新增（超連結）

% 保留原版的
\usepackage{cite}
\usepackage{graphicx}
\usepackage{xcolor}
```

---

## 標題

### 原版
```latex
\title{Conference Paper Title*\\
  {\footnotesize \textsuperscript{*}Note: Sub-titles are not captured}
  \thanks{Identify applicable funding agency here.}
}
```

### 客製化
```latex
\title{
  \fontsize{24pt}{28pt}\selectfont          ← 手動設定 24pt
  Wi-Fi Multi-Device LED Web Control System\\
  Based on Raspberry Pi Pico 2W\\[6pt]
  {\fontsize{14pt}{18pt}\selectfont         ← 中文副標題 14pt
   基於 Raspberry Pi Pico 2W 之 Wi-Fi 多機 LED 網頁控制系統}
}
```

---

## 作者

### 原版（6 位作者橫排）
```latex
\author{
  \IEEEauthorblockN{1\textsuperscript{st} Given Name Surname}
  \IEEEauthorblockA{\textit{dept. name of organization}\\
    \textit{name of organization}\\
    City, Country\\
    email address or ORCID}
  \and
  \IEEEauthorblockN{2\textsuperscript{nd} Given Name Surname}
  ...（重複 6 次）
}
```

### 客製化（單一作者）
```latex
\author{
  \IEEEauthorblockN{Author Name}
  \IEEEauthorblockA{
    Department of Mechanical Engineering\\
    School Name\\
    City, Country\\
    email@example.com}
}
```

---

## 文件結構流程

### 原版
```
\begin{document}
  \maketitle                    ← 標題（自動雙欄）
  \begin{abstract}...\end{abstract}  ← 摘要（左欄內）
  \begin{IEEEkeywords}...\end{IEEEkeywords}
  \section{Introduction}        ← 直接開始正文（雙欄）
  ...
\end{document}
```

### 客製化
```
\begin{document}
  \maketitle                    ← 標題（單欄）
  minipage{摘要}                ← 摘要（全寬手動排版）
  minipage{關鍵詞}              ← 關鍵詞（全寬）
  tabularx{目錄}                ← 目錄（原版沒有）
  \newpage                      ← 強制換頁
  \twocolumn                    ← 切換雙欄
  \section{緒論}                ← 第二頁開始正文
  ...
\end{document}
```

---

## 圖片

### 原版（單欄圖片）
```latex
\begin{figure}[htbp]
  \centerline{\includegraphics{fig1.png}}
  \caption{Example of a figure caption.}
  \label{fig}
\end{figure}
```

### 客製化（跨雙欄圖片）
```latex
\begin{figure*}[ht]                          ← figure* = 跨雙欄
  \centering
  \includegraphics[width=0.95\textwidth]{diagrams/01_system_arch.png}
  \caption{系統三層式架構圖}                     ← 中文標題
  \label{fig:system_arch}
\end{figure*}
```

> `figure` = 單欄圖片，`figure*` = 跨雙欄圖片。表格同理：`table` vs `table*`。

---

## 參考文獻

### 原版
```latex
\begin{thebibliography}{00}                   ← 00 = 預留 2 位數
\bibitem{b1} G. Eason, B. Noble, and I. N. Sneddon,
  ``On certain integrals of Lipschitz-Hankel type...,''
  Phil. Trans. Roy. Soc. London, vol. A247,
  pp. 529--551, April 1955.
\end{thebibliography}
```

### 客製化
```latex
\begin{thebibliography}{99}                   ← 99 = 預留 2 位數

% 期刊論文
\bibitem{ashton2009} K. Ashton, ``That `Internet of Things'
  thing,'' \textit{RFID J.}, vol.~22, no.~7, pp.~97--114,
  Jun. 2009.

% 網頁（加存取日期）
\bibitem{micropython2023} D. George, ``MicroPython -- Python
  for Microcontrollers,'' MicroPython.org,
  \url{https://micropython.org/} (accessed Apr. 10, 2026).

% 書籍（加出版地）
\bibitem{embedded_web2020} J. Yiu, \textit{The Definitive
  Guide to ARM Cortex-M Microcontrollers}, 3rd~ed.
  Oxford, U.K.: Newnes, 2020.
\end{thebibliography}
```

---

## 一張圖看懂差異

```
原版第一頁：                    客製化第一頁：
┌──────┬──────┐              ┌─────────────────┐
│Title │      │              │   Title (24pt)   │ ← 單欄全寬
│------│------│              │   中文副標題      │
│Abstr-│ I.IN-│              │   Author Info    │
│act   │TRODU-│              │                  │
│------│CTION │              │ Abstract--- ...  │ ← 全寬 9pt
│Index │      │              │ Index Terms---   │
│Terms │ A.   │              │──────────────────│
│      │Back- │              │ TABLE OF CONTENTS│ ← 原版沒有
│ I.IN-│groun-│              │ I. INTRO    IV.  │
│TRODU-│d     │              │ II. LIT     V.   │
│CTION │      │              │ III. SYS    VI.  │
│      │      │              │──────────────────│
└──────┴──────┘              └─────────────────┘

原版第二頁：                    客製化第二頁：
┌──────┬──────┐              ┌──────┬──────┐
│ cont-│      │              │ I.緒論│      │ ← 雙欄開始
│ inue │      │              │      │      │
│ two  │      │              │ A.研究│      │
│ col  │      │              │ 背景  │      │
└──────┴──────┘              └──────┴──────┘
```
