---
layout: post
title: "More Control for Free ! Image Synthesis with Semantic Diffusion Guidance (SDG)"
date: 2024-02-07
category: paper
lang: zh-Hant
---

![](/assets/img/blog/semantic-diffusion-guidance/01.png){: loading="lazy"}

<div class="paper-info" markdown="1">
<p class="paper-info-label">Paper Info</p>

- <strong>期刊/會議 :</strong> WACV 2023
- <strong>簡述 :</strong> 本篇提出一種 Diffusion based Model 可以 guide by 圖片和 Text，尤其在 Image Guided 時不只是可以生成為 Guidance 圖片的風格，還可以根據 Guidance 圖片的架構和動作進行生成。並且此方法是 Classifier Guidance 的方法，所以可以利用 Pre-train Diffusion Model 來訓練 Classifier
- [Liu\_More\_Control\_for\_Free\_Image\_Synthesis\_With\_Semantic\_Diffusion\_Guidance\_WACV\_2023\_paper.pdf (thecvf.com)](https://openaccess.thecvf.com/content/WACV2023/papers/Liu_More_Control_for_Free_Image_Synthesis_With_Semantic_Diffusion_Guidance_WACV_2023_paper.pdf)

</div>

---

## 1. 動機/目標

生成模型除了用 Text 來引導生成外，圖片引導也是很重要的任務，譬如像是 "生成跟我家的貓類似的貓的圖片"，這種任務很難以文字描述。

但現行圖片引導的 Diffusion Model 通常只能將圖片轉為特定風格，或是根據輸入的 Layout, Scene Graph 來產生圖片 (A to B)，而不是根據引導圖片生成生成相似的圖片(架構、風格)      (A to ~A)。

所以本篇研究提出新的 Diffusion Model 架構，使其可以 Guided by 圖片，也同時可以 Guided by Text。

---

## 2.方法

![](/assets/img/blog/semantic-diffusion-guidance/02.png){: loading="lazy"}

Semantic Diffusion Guidance (SDG) 是 Classifier Guidance 的方法，所以可以使用 Pre-Train Diffusion Model 在此 Guidance 上。這邊方法會分為 5 個部分講解 :

- 2-1. Guiding Diffusion Model 的方式
- 2-2. Language Guidance
- 2-3. Self-supervised Finetuning of CLIP without Text Annotations
- 2-4. Image Guidance
- 2-5. Multimodal Guidance (Text + Image)
### 2-1. Guiding Diffusion Model 的方式

Diffusion Model 在訓練時的目的是要利用 x\_t 預測 x\_{t-1}，可以寫成以下公式 :

![](/assets/img/blog/semantic-diffusion-guidance/03.png){: loading="lazy"}

其中的 mean 和 variance 就會是我們模型要預測的結果。如果在 Diffusion Model 加上一個條件 y 來當 Guidance 時，根據 \[2\] 中的 Classifier Guidance 可以推導出以下式子 :

![](/assets/img/blog/semantic-diffusion-guidance/04.png){: loading="lazy"}

Z 是一常數，而 p( y | x\_t-1 ) 是 x\_t-1 為 y 類的機率，並可以大約等於以下式

![](/assets/img/blog/semantic-diffusion-guidance/05.png){: loading="lazy"}

其中的 mean 和 variance 都是模型的預測 output，而 g 是以下定義

![](/assets/img/blog/semantic-diffusion-guidance/06.png){: loading="lazy"}

最後我們定義一個 Guidance Function 來取代 g，並用來用條件 y  guide diffusion process :

![](/assets/img/blog/semantic-diffusion-guidance/07.png){: loading="lazy"}

在之後會說到此 Guidance Function 其實是一個 similarity，所以可以使每 step 的 x 都測量相關性，並越來越靠近 y 類別的圖片，而 y 可以為 text, image 或是多模態的 guidance。

最終演算法的 pseudo code 如下 :

![](/assets/img/blog/semantic-diffusion-guidance/08.png){: loading="lazy"}

### 2-2. Language Guidance

CLIP \[3\] 是很常用以實現 Text guidance 的嵌入方法，在 SDG 中我們會將 x 送入 CLIP 的 Image encoder(E\_i) 並且與 Text embedding 計算 similarity，而 similarity 的結果就是 Guidance Function 的結果。

![](/assets/img/blog/semantic-diffusion-guidance/09.png){: loading="lazy"}

但在 2-1 可以看到，每一個 reverse diffusion step 的 x \_t 都會要送入 Guidance Function，CLIP 的 Image Encoder 是沒辦法處理不同 time step noise 的 Image x\_t。

所以這邊在 Image Encoder 會同時將時間 t 輸入，並利用  adaptive batch normalization layers 嵌入其中，然後 fine-tune CLIP Image Encoder，使 Image Encoder 可以學到不同 noise 的圖片輸入。

### 2-3. Self-supervised Finetuning of CLIP without Text Annotations

這邊再細講一下如何 fine-tune CLIP Image Encoder，這邊訓練的目的是希望 CLIP Image Encoder 可以學習到在 noise image 輸入時還是可以得到接近的 embedding。

所以我們給與 N 對的 image pair，此 pair 為相同 image 但是會是 {x\_0, x\_t} 的 clean and noise pair，然後計算資料的 similarity，最大化相同圖片 pair 的 similarity，並最小化不同圖片 pair 間的 similarity (文中用 negative and positive 代稱)

### 2-4. Image Guidance

Image Guidance 的方式其實大同小異，就是計算 Guidance Image 和 x embedding 的 similarity 來 guide diffusion process，注意: 兩者都會針對 t 添加 noise，模型使用 CLIP Image Encoder。

這邊比較特別的是有分成 "Image Content Guidance" 與 "Image Style Guidance"，前者是針對圖片內容作引導，後者則是針對圖片風格做引導

#### \[Image Content Guidance\]

![](/assets/img/blog/semantic-diffusion-guidance/10.png){: loading="lazy"}

Content Guidance 就是直接對 embedding 計算 similarity，此種 embedding 會含有影像 high-level 的 semantics 資訊，所以可以引導生成相似內容的圖片。

另外，如果想生成相似結構、pose、viewpoint 的圖片，因為直接計算 embedding 損失了 spatial 資訊，所以可以改以下式計算 similarity :

![](/assets/img/blog/semantic-diffusion-guidance/11.png){: loading="lazy"}

不同的是，此式會計算 Image Encoder 中第 j layer 的 feature map 之間的 similarity，使其保留 spatial 資訊，共享相同的結構。

#### \[Image Style Guidance\]

![](/assets/img/blog/semantic-diffusion-guidance/12.png){: loading="lazy"}

Style 的資訊則是會用 Image Encoder 第 j layer 的 feature map 經過 Gram matrices \[4\] 再計算 similarity。

### 2-5 . Multimodal Guidance

當我們今天想要用多種模態的資訊同時去 Guide model 時 (例如前述的 Text & Image) 可以用以下的線性函數結合兩 Guidance Function，並且透過調整權重來決定 Guidance 的影響力。

![](/assets/img/blog/semantic-diffusion-guidance/13.png){: loading="lazy"}

---

## 3. Result

![](/assets/img/blog/semantic-diffusion-guidance/14.png){: loading="lazy"}

這邊就不詳述比較的結果了，直接看看生成的圖

### Language Guidance

![](/assets/img/blog/semantic-diffusion-guidance/15.png){: loading="lazy"}

### Image Guidance

![](/assets/img/blog/semantic-diffusion-guidance/16.png){: loading="lazy"}

### Image Guidance : Style guidance & 相似架構生成

![](/assets/img/blog/semantic-diffusion-guidance/17.png){: loading="lazy"}

### Multimodal Guidance

![](/assets/img/blog/semantic-diffusion-guidance/18.png){: loading="lazy"}

---

## 4. Reference

- \[1\]. More Control for Free ! Image Synthesis with Semantic Diffusion Guidance
- \[2\]. Diffusion Models Beat GANs on Image Synthesis
- \[3\]. Learning Transferable Visual Models From Natural Language Supervision (CLIP)
- \[4\]. C4Synth: Cross-Caption Cycle-Consistent Text-to-Image Synthesis
