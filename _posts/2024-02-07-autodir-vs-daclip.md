---
layout: post
title: "結合 CLIP 和 Diffusion 的 All-in-One Image Restoration Method : AutoDIR vs DA-CLIP"
date: 2024-02-07
category: paper
lang: zh-Hant
---

<div class="paper-info" markdown="1">
<p class="paper-info-label">Paper Info</p>

- AutoDIR : [\[2310.10123\] AutoDIR: Automatic All-in-One Image Restoration with Latent Diffusion (arxiv.org)](https://arxiv.org/abs/2310.10123)
- DA-CLIP : [\[2310.01018\] Controlling Vision-Language Models for Universal Image Restoration (arxiv.org)](https://arxiv.org/abs/2310.01018)

</div>

在這次的筆記我會概述 AutoDIR 和 DA-CLIP 的方法，並且對兩者進行比較，會選擇這兩篇的原因是，1)方法的大方向相似，2) 兩者皆是在差不多時間放上 arxiv，並且方法也蠻有趣的，所以這邊記錄一下。

---

## 1.動機/目標

兩者的目標與很簡單，就是想利用一個 Classifier guide diffusion model 去除 Image Degradation。

但在 AutoDIR 中有提到以往的 Image Restoration model 有幾種缺點，如有些會使用 degradation function 來進行 restore (e.g. DDRM, DDNM)，但每當要處理一種 Degradation 就必須先知道他的 degradation function，並且難以用在複雜的 Degradation。

另一種是 end-to-end 的 restoration model，因為非生成模型，只能依靠其受損的圖片進行修復，導致細節的丟失。

---

## 2.方法介紹

這邊先介紹兩方法相同的大框架，再來細講架構和不同的地方。兩者模型訓練的方式主要有兩步驟 :

1. Train CLIP based Model
2. Train diffusion model (guided by CLIP based model)

CLIP 本身主要是針對影像中的 semantics 資訊做理解，為了讓 CLIP 也可以理解 Degradation 資訊，這邊的第一步驟就會是希望 CLIP 可以學到區分出不同的 Degradation，並且得到不同的 Prompt 來 Guide Diffusion Model。

第二個部分則是同 Classifier-free guidance 那樣訓練 diffusion model 做 Image Restoration。

![](/assets/img/blog/autodir-vs-daclip/01.png){: loading="lazy"}

### 2-1. AutoDIR :

<div class="img-row"><img src="/assets/img/blog/autodir-vs-daclip/02.png" alt="" loading="lazy"><img src="/assets/img/blog/autodir-vs-daclip/03.png" alt="" loading="lazy"></div>

左圖為 AutoDIR 的整體架構，其中的 Blind Image Quality Assessment (BIQA) 為 CLIP-based 的 Model (如右圖)。<strong>BIQA 的訓練方式是去 finetune CLIP 的 Image Encoder</strong>，讓不同 Degradation 的 Image 去 align 對應的 prompt，像是圖中的 A photo needs {blur} artifact reduction， 就會對應 blur 的圖片。

BIQA 會辨識 Image Degradation 並對其對應 prompt 做加權，此外也允許 User 可以自己輸入 prompt 做控制。

在這章我會 focus 在講解 BIQA 的訓練以及使用，Stage 2 訓練 diffusion model 就和 latent diffusion 一致。補充一下，左圖最後的 structural correction module 只是用來加強因 latent diffusion 所損失的細節，就不多做敘述了。

以下會先介紹用來訓練 BIQA 的兩種 loss function 和其功用，以及 BIQA 訓練完是如何做使用的。

#### BIQA Training Loss 1

第一種 loss 主要是用來分類出 Image 是屬於哪種 Degradation，首先會計算 embedding 間的 similarity，並將 不同 prompt 的 similarity 換成機率，如以下兩式 :   
(I=image, T=Text, c=Degradation class, K=number of class )

![](/assets/img/blog/autodir-vs-daclip/04.png){: loading="lazy"}

![](/assets/img/blog/autodir-vs-daclip/05.png){: loading="lazy"}

之後再計算此機率與 ground truth 機率的差距即可，注意 : gt 的機率為對應類別的 prompt 機率=1 其餘為 0

![](/assets/img/blog/autodir-vs-daclip/06.png){: loading="lazy"}

#### BIQA Training Loss 2

第二種 loss 則是用來訓練  BIQA 可以區分出 clean image 和 degraded image，讓模型真正 focus 在 Image Degradation information 而非 semantic content :

![](/assets/img/blog/autodir-vs-daclip/07.png){: loading="lazy"}

最後 loss 可以用下式表示

![](/assets/img/blog/autodir-vs-daclip/08.png){: loading="lazy"}

#### BIQA 使用

在訓練結束後，會用 similarity 得到的機率乘上 text embedding，並且用加權後的 embedding 做 guidance

![](/assets/img/blog/autodir-vs-daclip/09.png){: loading="lazy"}

這邊可以來看看 guidance 的 cross attention map，所呈現的結果還蠻驚豔的 !

![](/assets/img/blog/autodir-vs-daclip/10.png){: loading="lazy"}

#### Zero-Shot on Multiple Unknown Degradations

AutoDIR 也表示可以處理一些多種 unknown degradation 合併的情況，步驟會是對 Image 執行數次 restoration，每一次模型都可以去除某種偵測到的 degradation，如下圖所示，並且可以對比另一種 zero-shot 方法 GDP 的結果。

![](/assets/img/blog/autodir-vs-daclip/11.png){: loading="lazy"}

![](/assets/img/blog/autodir-vs-daclip/12.png){: loading="lazy"}

#### User Control

前面有說到，BIQA 除了會自動偵測 Image Degradation 外，也可以由 User 自己輸入 prompt，這邊也可以看到一些有趣的結果

![](/assets/img/blog/autodir-vs-daclip/13.png){: loading="lazy"}

---

### 2-2 DA-CLIP

![](/assets/img/blog/autodir-vs-daclip/14.png){: loading="lazy"}

DA-CLIP 的想法與 AutoDIR 的想法蠻像似的，最主要的差別就是 CLIP based 的 model 設計不太一樣。

左圖就是 DA-CLIP 方法的設計，可以看到對比 AutoDIR 直接 fine tune Image encoder，他選擇訓練一個新的 Encoder (Controller) 保留原來 CLIP 的 image encoder，並且利用兩個 Encoder 的 embedding 來 guide diffusion model，最主要是因為原來 CLIP Image Encoder 可以 focus 在場景的語意資訊，新的 Controller 則主要可以負責處理、偵測 Degradation 的資訊。

以下會講解他的設計，以及一些有趣的小細節。

#### DA-CLIP & Image Controller 設計

CLIP 的 Image Encoder 可以和圖片語意的文字對齊，但是很難處理圖片品質的資訊，所以 DA-CLIP 在保留原來語意資訊的情況下，另外訓練一個 Controller 來預測圖片的 Degradation，並同時間影響 Image Encoder，使其可以得到更好的語意資訊。

Image Controller 的架構與 Image Encoder 完全相同 (如下圖)，並且初始化參數也相同，但 Controller 和 Encoder 之間有使用簡單的 dense layer 連結，並且參數是由 0 開始初始化，這邊的設計我覺得與 ControlNet 有點類似。

此外 Controller 最後會產生一個 embedding 並且與不同的 "Degradation text embedding" align (如圖中是 snowy)，目的是為了學習偵測不同的 Degradation。

![](/assets/img/blog/autodir-vs-daclip/15.png){: loading="lazy"}

#### Image Controller Training Loss

Controller 的訓練主要由兩個 Loss 組成，分別是 Image Encoder 與 Text Encoder(semantic text) embedding 的 similarity，另外一個是 Controller 與 Text Encoder(degradation text) 的 similarity，如下式。

![](/assets/img/blog/autodir-vs-daclip/16.png){: loading="lazy"}

公式的符號可參照上面的架構圖。

![](/assets/img/blog/autodir-vs-daclip/17.png){: loading="lazy"}

#### Embed 到 Diffusion Model 的秘辛 : Prompt of Degradation

![](/assets/img/blog/autodir-vs-daclip/18.png){: loading="lazy"}

DA-CLIP 在 embed guidance 時有一些有趣的小設計，第一個是 Degradation embedding 的步驟。

Degradation embedding 在 embed 到 Diffusion Model 前會先經過一個 Prompt 模塊，此模塊會訓練一組 learnable Prompt，並且利用 Degradation Embedding 當成權重，對 prompt 進行加權。

在論文中說這種方式可以提升效果，但其實並沒有 Ablation Study 有證明此事，不然我覺得直接用 Degradation 應該效果差不多。

#### Embed 到 Diffusion Model 的秘辛 : How To Embed

這邊有一點蠻有趣的，DA-CLIP 不只像以往用 Crosses Attention embed，因為她有 content (semantic) 和 degradation 兩種 embedding (見模型架構圖)。

所以這邊 content embedding 是用 crosses embed，degradation embedding 則是攤平和 time embedding concat 一起 embed 到 ResBlock 中 (在 code 中發現的)。

#### Implement 細節

這邊就不說太多，DA-CLIP 這邊的 CLIP 是由 BLIP\[3\] 修改而成，Diffusion Model 也不是用普通的 diffusion process 而是用 Image Restoration SDE \[4\]。

---

## 3.實驗結果

#### AutoDIR 的結果 :

雖然 AutoDIR 結果看起來不錯，但只比較兩個模型有點太少了，應該再比較其他類似的方法像是 AirNet、PromptIR…

![](/assets/img/blog/autodir-vs-daclip/19.png){: loading="lazy"}

#### DA-CLIP 的結果 (PSNR & LPIPS(Perceptual))

DA-CLIP 同樣也有不錯的結果，但可以發現 PSNR 的表現有許多是輸給 PromptIR，但 Perceptual 相關的 Loss 表現的就好很多。

![](/assets/img/blog/autodir-vs-daclip/20.png){: loading="lazy"}

![](/assets/img/blog/autodir-vs-daclip/21.png){: loading="lazy"}

---

## 4.結論與比較

#### 方法比較

AutoDIR 其實就是用一個分類器來 guide diffusion，但因為訓練的 prompt 只限於在幾個 Degradation，所以似乎不是太能體現出 CLIP 對於影像理解的優勢。

不過 User 可以自己下 Prompt 的實驗蠻有趣的，也許之後如果需要翻過來生成 Degradation 時可以用來調整 Degradation 大小 (?)。

而 DA-CLIP 比較酷的事，他保留了原來 CLIP 的 Image Encoder 並且也用來做 guidance，除了 Degradation 資訊外這樣的語意資訊也許有助於還原場景。

#### 結論與未來方向

雖然這兩個方法均獲的不錯的效果，但像在 DA-CLIP 中也有提到他無法處理 Multi-Degradation，在 AutoDIR 雖然可以處理類似問題，但也是要讓模型重複跑兩次，所以處理 Multi-Degradation 是一個研究方向。

目前我自己的想法是用 Classifier Guidance 的方式每 step 都能有不相同的 guidance，來漸漸 restore 影像。

再來是對於 Out-Of-Distribution Data 的問題，我用雨舉例(下圖)，當然很有可能是因為 DA-CLIP 是 Train 在 Rain1800 Dataset 上，所以對其他 dataset 的效果不好，但這種 OOD 是否能用 Pre-Train Diffusion Model 解決呢 ? 感覺也是可以嘗試優化的方向。

![](/assets/img/blog/autodir-vs-daclip/22.png){: loading="lazy"}

Dataset : RainDS
{: .caption}

---

## 5.Reference

- \[1\]. [\[2310.10123\] AutoDIR: Automatic All-in-One Image Restoration with Latent Diffusion (arxiv.org)](https://arxiv.org/abs/2310.10123)
- \[2\]. [\[2310.01018\] Controlling Vision-Language Models for Universal Image Restoration (arxiv.org)](https://arxiv.org/abs/2310.01018)
- \[3\]. [\[2201.12086\] BLIP: Bootstrapping Language-Image Pre-training for Unified Vision-Language Understanding and Generation (arxiv.org)](https://arxiv.org/abs/2201.12086)
- \[4\]. [\[2301.11699\] Image Restoration with Mean-Reverting Stochastic Differential Equations (arxiv.org)](https://arxiv.org/abs/2301.11699)
