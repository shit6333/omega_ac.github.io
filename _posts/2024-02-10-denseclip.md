---
layout: post
title: "DenseCLIP"
date: 2024-02-10
category: paper
lang: zh-Hant
---

<div class="paper-info" markdown="1">
<p class="paper-info-label">Paper Info</p>

- <strong>期刊/會議 :</strong> CVPR 2022
- <strong>簡述 :</strong> 本篇提出一種基於 language prior 做 Dense prediction(e.g. segmentation) 的方法，此方法利用 CLIP 對於影像與語言之間理解的特性，合併 text embedding 與 image encoder 的 feature map 成為 score map，並利用此結合視覺與語言的資訊，強化 prediction 的結果。
- [Rao\_DenseCLIP\_Language-Guided\_Dense\_Prediction\_With\_Context-Aware\_Prompting\_CVPR\_2022\_paper.pdf (thecvf.com)](https://openaccess.thecvf.com/content/CVPR2022/papers/Rao_DenseCLIP_Language-Guided_Dense_Prediction_With_Context-Aware_Prompting_CVPR_2022_paper.pdf)

</div>

---

## 1. 動機

現在許多研究將視覺與語言結合來得到更好的成果，在影像分類上，許多研究發現 CLIP 能很好的對影像進行 zero shot 的分類，並且有不錯的效果。

CoOp 和 CoCoOp 在之後提出使用 learnable prompt 做影像分類，並得到更好的成績。

但如果想將 CLIP 使用到 Dense Prediction 也就是 pixel-wise 的 prediction 的任務，會遇到一些挑戰，因為 CLIP 的 image embedding 主要是基於 Instance 的影像資訊 (image-text)，而非 pixel level 資訊，所以無法將特徵直接用於 dense prediction。

於是本篇提出了使用 image encoder 的 feature map 而非 image embedding，引入了空間的資訊，並結合 text embedding 的資訊提供 pixel-text 的 score map，提升預測效果，此外更使用了 learnable prompt 結合 vision information 得到更好的 prompt 加強了預測。

---

## 2. 方法

![](/assets/img/blog/denseclip/01.png){: loading="lazy"}

fig.1 整體架構圖
{: .caption}

這邊簡單講一下模型的 pipline 設計，首先要進行 dense prediction 的 image 會輸入 image encoder 中，使用輸出的 image embedding (spatial feature) 和 learnable prompt 經過 transformer block 後得到 based on vision 的 prompt，並利用此與 image embedding 做內積，得到 score map，最後 concat score map 與 image embedding 並訓練一個 decoder 做預測。

在 DenseCLIP 中的核心思想就是利用 pretrain model (CLIP) 的 language prior 來增強預測結果，通常使用 pretrain model 的方式會是 fine-tune，也就是 implicit 的方法 (本作有使用)。

除此之外，在 DenseCLIP 也使用了 explicit 的方法，也就是利用 pixel-text matching 合成 score map，以下會對此進行深入講解

---

#### (1). CLIP Image Encoder embedding & feature

這裡先簡介一下 CLIP 的 image embedding 與 feature，一般我們使用 CLIP 時的 image embedding 並不是原本 CLIP image encoder 的 output feature。

以 ResNet 舉例，CLIP image encoder 的 output 會是 4x4 的 feature map，這個 feature 會再經過 GAP 成為 global feature，再 concat feature map 送到 self attention 後得出最終的 global feature 以及 spatial feature，而 global feature 就是我們平常使用的 image embedding。

在 DenseCLIP 中為了處理 pixel-text 的融合，所以會需要 spatial 資訊，所以在這邊他們指出了 spatial feature 的兩項優點。

- spatial feature 帶有空間資訊，可以當作 feature map 使用
- 因為 self-attention 對於每個 input 的資訊分配是對稱的，所以 spatial feature 也同使擁有 global feature 的資訊。

DenseCLIP 也因以上特性，設計出可以 align text and pixel 的 score map。

---

#### (2). Score Map

為了做到 text-pixel matching，DenseCLIP 使用了上篇所提及 image encoder 的 spatial feature (z)，以及 text prompt (t) 進行內積來得到 score map (s)，就是 pixel-text matching 的結果，如下式，k 為 k 個 class 的 text prompt，如 "a photo of a \[CLS\]"。

![](/assets/img/blog/denseclip/02.png){: loading="lazy"}

score map 同時也代表了在低解析度的 segmentation 的結果，所以可以用來計算一個 segmentation loss，並直接 concat image embedding (spatial feature) 送入 decoder。

---

#### (3). Prompting

前面有說到，要得到 score map 會需要 text prompt，在 DenseCLIP 中有使用基於 CoOp 方法所訓練的 learnable prompt 作為 baseline，但 DenseCLIP 另外提出了利用 visual context 來 refine prompt，在這邊他們提出了以下兩種 context aware prompting 的方法。

<strong>Pre-model Prompting</strong>

![](/assets/img/blog/denseclip/03.png){: loading="lazy"}

fig.2 pre-model prompting
{: .caption}

pre-model prompting 將 image embedding 送入 transformer block 當中，並且<strong>訓練一組 learnable queries</strong>，輸出 text context，此 text 再送入 text encoder 得到 prompt(t)。

<strong>Post-model Prompting</strong>

![](/assets/img/blog/denseclip/04.png){: loading="lazy"}

fig.3 Post-model prompting
{: .caption}

post-model prompting 是設一組 learnable prompt 輸入 text encoder 得到 class embedding 後再與 image embedding 一起送入 Transformer block 中，最後得到所需的 prompt

<strong>Prompting 方法比較</strong>

DenseCLIP 中最後是使用 post-model prompting，因為有以下兩優點 :

- 更有效率，因為 pre-model prompting 在 training/testing 時都會需要經過 text encoder，但 post-model prompting 可以只記錄訓練好的 text embedding (class embedding)
- 結果顯示 post-model prompting 得到的預測分數更好

---

#### (4). Loss Function

DenseCLIP 可以用在兩種任務上，Segmentation 和 Object Detection，也分別使用不同的 loss function。

<strong>Segmentation</strong>

![](/assets/img/blog/denseclip/05.png){: loading="lazy"}

這邊的 s 是指 score map 並除上一個 eta 常數，y 指 ground truth，並計算其 cross entropy。  
 (文章好像沒提到，但應該也可以用在模型 output)

<strong>Object Detection & Instance Segmentation</strong>

![](/assets/img/blog/denseclip/06.png){: loading="lazy"}

物件偵測因為沒有 ground truth，所以作者利用 bounding box 的範圍標註出物件位置的 binary 資訊 y \[0,1\]，loss function 也改成 binary cross entropy。

---

## 3. 結果與討論

DenseCLIP 的結果當然是拿到了 semantic segmentation 的 SOTA，這邊就不仔細詳列 Results。

在 DenseCLIP 我覺得最有趣的還是使用 CLIP 的方式，大部分引入 CLIP 資訊的 work 會只使用 text 的資訊 (e.g. conditional diffusion) 或是再加上 image embedding (e.g. DA-CLIP)，但在這邊使用了 image encoder 的 score map，並且結合 text information，成為帶 semantic 與 spatial 資訊的 score map。

如果能將類似 score map 的想法利用到其他的任務上，像是 multi degradation restoration 應該會有不錯的效果。

---

## 4. Reference

- [DenseCLIP](https://openaccess.thecvf.com/content/CVPR2022/papers/Rao_DenseCLIP_Language-Guided_Dense_Prediction_With_Context-Aware_Prompting_CVPR_2022_paper.pdf)
- [CoOp](https://arxiv.org/abs/2109.01134)
- [CoCoOp](https://arxiv.org/abs/2203.05557)
