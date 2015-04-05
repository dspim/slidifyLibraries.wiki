---
title       : 投影片標題
subtitle    : 智庫驅動
author      : 講者
job         : 
framework   : io2012-dsp
highlighter : highlight.js
hitheme     : zenburn
widgets     : [mathjax]            # {mathjax, quiz, bootstrap}
mode        : selfcontained # {standalone, draft}
knit        : slidify::knit2slides
--- &twocol .largecontent

```{r setup, include=FALSE, cache=FALSE}
# 載入所有需要用到的套件、預設值的修正、環境的調整
library(knitr)
library(magrittr)
library(xtable)
# 預設echo為FALSE, cache為TRUE
opts_chunk$set(echo = FALSE, cache=TRUE) 
# 一個方便嵌入圖片的helper function
fig <- function(path, size = 100) {
  sprintf("<img src='assets/img/%s' style='max-width: %d%%;max-height: %d%%'></img>", 
          path, size, size)
}
```

## 這頁有兩欄

*** =left

### 左欄

*** =right

`r fig("wush.jpg")`

--- .dark .segue

## 這頁會變暗

--- &vcenter .largecontent

## 標題在左上

- 內文在中間
- 內文在中間
- 內文在中間

