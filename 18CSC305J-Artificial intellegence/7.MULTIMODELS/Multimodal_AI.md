# Multimodal AI

## Index

- [1. Foundations](#1-foundations)
  - [1.1 What Multimodal Means](#what-multimodal-means)
  - [1.2 Modalities and Their Encoders](#modalities-and-their-encoders)
  - [1.3 Multimodal Tasks](#multimodal-tasks)
  - [1.4 The Five Core Challenges](#five-core-challenges)
- [2. Turning Each Modality into Tokens](#2-turning-each-modality-into-tokens)
  - [2.1 Text](#tokens-text)
  - [2.2 Images: Vision Transformer Patches](#tokens-images)
  - [2.3 Audio](#tokens-audio)
  - [2.4 Video](#tokens-video)
  - [2.5 Continuous vs Discrete Tokens](#continuous-vs-discrete-tokens)
- [3. Fusion: Where the Modalities Meet](#3-fusion)
  - [3.1 Early, Intermediate and Late Fusion](#early-intermediate-late-fusion)
  - [3.2 Choosing a Fusion Strategy](#choosing-a-fusion-strategy)
- [4. Shared Embedding Space: Contrastive Models (CLIP Family)](#4-shared-embedding-space)
  - [4.1 How CLIP Is Trained](#how-clip-is-trained)
  - [4.2 Zero-shot Classification and Cross-modal Search](#zero-shot-and-search)
  - [4.3 After CLIP: ALIGN, SigLIP, ImageBind](#after-clip)
- [5. Vision-Language Models (Multimodal LLMs)](#5-vision-language-models)
  - [5.1 The Three Parts: Encoder, Projector, LLM](#vlm-three-parts)
  - [5.2 Projector Types](#projector-types)
  - [5.3 Architecture A: Unified Embedding (Decoder-only)](#arch-a-unified-embedding)
  - [5.4 Architecture B: Cross-Attention](#arch-b-cross-attention)
  - [5.5 Architecture C: Native Early Fusion](#arch-c-native-early-fusion)
  - [5.6 Comparing the Three Architectures](#comparing-architectures)
  - [5.7 High-Resolution Images and Video](#high-resolution-and-video)
- [6. Training a Vision-Language Model](#6-training-a-vlm)
  - [6.1 Stage 1: Alignment Pretraining](#stage-1-alignment)
  - [6.2 Stage 2: Visual Instruction Tuning](#stage-2-instruction-tuning)
  - [6.3 Stage 3: Preference Alignment and Reasoning RL](#stage-3-alignment-and-rl)
  - [6.4 What Is Frozen at Each Stage](#what-is-frozen)
- [7. Multimodal Generation](#7-multimodal-generation)
  - [7.1 Evolution of Image Generation](#evolution-of-image-generation)
  - [7.2 Diffusion Models](#diffusion-models)
  - [7.3 Latent Diffusion and Text Conditioning](#latent-diffusion)
  - [7.4 Diffusion Transformers and Flow Matching](#diffusion-transformers)
  - [7.5 Video Generation](#video-generation)
  - [7.6 Unified Understanding and Generation](#unified-understanding-generation)
- [8. Speech, Audio and Omni Models](#8-speech-audio-omni)
  - [8.1 Cascaded vs End-to-End Voice](#cascaded-vs-end-to-end)
  - [8.2 Speech Recognition: Whisper](#whisper)
  - [8.3 Speech Generation: Neural Codecs and TTS](#speech-generation)
  - [8.4 Omni Models: Any-to-Any](#omni-models)
- [9. Vision-Language-Action Models](#9-vision-language-action)
- [10. Evaluation and Typical Problems](#10-evaluation-and-problems)
  - [10.1 Benchmarks](#benchmarks)
  - [10.2 Typical Problems](#typical-problems)
- [11. Applying Multimodal AI in Real Systems](#11-applying-multimodal-ai)
  - [11.1 Fusing Multiple Intelligence Sources](#fusing-intelligence-sources)
  - [11.2 Where Multimodal Models Help](#where-multimodal-models-help)
  - [11.3 Interview Line](#interview-line)
- [12. Timeline of Multimodal Models](#12-timeline)
- [13. Summary: The End-to-End Picture](#13-summary)
- [14. Sources and Further Reading](#14-sources)

> Pretraining, fine-tuning, LoRA and knowledge distillation are LLM topics and now live in [NLP Notes, section 6](../6.NLP/NLP%20Notes.md#6-llm-training). Encoder and decoder types are in [NLP Notes, section 3.2](../6.NLP/NLP%20Notes.md#encoders-and-decoders).

---

<a id="1-foundations"></a>

# 1. Foundations

<a id="what-multimodal-means"></a>

## 1.1 What Multimodal Means

A **multimodal** model works with more than one kind of data: text, images, audio, video, or sensor data such as radar and infrared.

The key problem is to **put every modality into a common space** so the model can compare them ("does this caption match this photo?") and combine them ("answer this question about this chart").

| | Unimodal | Multimodal |
|---|---|---|
| Input | One type (only text, or only images) | Several types together |
| Example | GPT-3, ResNet | CLIP, GPT-4o, Gemini, Qwen-VL |
| Strength | Simple, mature | Richer context, closer to how humans perceive |

<a id="modalities-and-their-encoders"></a>

## 1.2 Modalities and Their Encoders

A **modality** is one kind of data. Each one starts with its own encoder, which turns raw data into vectors.

| Modality | Raw form | Typical encoder |
|---|---|---|
| Text | Characters → tokens | BERT-type encoder, or the LLM's own embedding table |
| Image | Pixel grid | CNN (ResNet) or Vision Transformer (ViT, CLIP-ViT, SigLIP) |
| Audio / speech | Waveform → mel spectrogram | Spectrogram transformer (Whisper encoder), audio codec |
| Video | Sequence of frames (+ audio track) | ViT per frame + temporal pooling, or 3D patches |
| Radar / infrared / depth / LiDAR | Sensor grids, point clouds | Specialised CNNs, point-cloud networks; general models handle these poorly |

<a id="multimodal-tasks"></a>

## 1.3 Multimodal Tasks

| Family | Input → Output | Examples |
|---|---|---|
| **Understanding** | Image/video/audio + text → text | Captioning, visual question answering (VQA), OCR, chart and document reading |
| **Retrieval** | Text ↔ image/audio | Search photos with a sentence, find similar images |
| **Generation** | Text → image / video / audio | Text-to-image (Stable Diffusion, DALL-E), text-to-video (Sora, Veo), text-to-speech |
| **Any-to-any** | Any mix → any mix | GPT-4o, Gemini, Qwen-Omni: talk, see and speak in one model |
| **Action** | Image + instruction → robot action | Vision-language-action models (RT-2, π0) |

<a id="five-core-challenges"></a>

## 1.4 The Five Core Challenges

From the standard survey taxonomy (Baltrušaitis et al., 2018):

1. **Representation**: how to turn each modality into vectors that keep the useful information.
2. **Alignment**: which part of one modality matches which part of another (this word ↔ this image region).
3. **Fusion**: where and how to combine modalities (section 3).
4. **Translation**: converting one modality into another (image → caption, text → image).
5. **Co-learning**: using a data-rich modality to help a data-poor one (e.g., text supervision for images in CLIP).

---

<a id="2-turning-each-modality-into-tokens"></a>

# 2. Turning Each Modality into Tokens

Modern multimodal models are almost all **transformers**, and transformers read a sequence of vectors. So the first job is to turn every modality into a sequence of "tokens".

<a id="tokens-text"></a>

## 2.1 Text

Text → subword tokens (BPE / SentencePiece) → embedding vectors. Same as any LLM (see NLP Notes).

<a id="tokens-images"></a>

## 2.2 Images: Vision Transformer Patches

The **Vision Transformer (ViT, 2020)**, from the paper "An image is worth 16x16 words":

1. Cut the image into fixed-size patches (e.g., 16×16 or 14×14 pixels).
2. Flatten each patch and project it with a linear layer → one vector per patch.
3. Add position embeddings so the model knows where each patch was.
4. Run a transformer encoder over the patch sequence.

**Token count:**

$$
\text{tokens} = \frac{H}{P} \times \frac{W}{P}
$$

- 224×224 image, patch 16 → 14 × 14 = **196 tokens**
- 336×336 image, patch 14 → 24 × 24 = **576 tokens** (LLaVA-1.5)

This is why images are "expensive" in a context window: one picture can cost hundreds or thousands of tokens.

<a id="tokens-audio"></a>

## 2.3 Audio

1. Waveform (e.g., 16,000 samples per second) → **log-mel spectrogram**, an image-like grid of time × frequency.
2. A transformer encoder (e.g., Whisper's) turns spectrogram frames into vectors, roughly one token per 20–40 ms.
3. For generation, **neural audio codecs** (SoundStream, EnCodec) compress audio into discrete codes that an LLM can predict like words.

<a id="tokens-video"></a>

## 2.4 Video

- Video = frames over time. Sample frames (e.g., 1–2 frames per second), encode each with a ViT, add time positions.
- Or cut the video into **3D "tubelet" / spacetime patches** (a patch covers a few frames), as in ViViT and Sora.
- Video is very token-heavy, so models merge or drop similar tokens across frames.

<a id="continuous-vs-discrete-tokens"></a>

## 2.5 Continuous vs Discrete Tokens

| | Continuous tokens | Discrete tokens |
|---|---|---|
| What | Real-valued vectors from an encoder | Integer codes from a codebook (VQ-VAE, VQ-GAN, audio codec) |
| Used for | Understanding (LLaVA, Qwen-VL) | Generation in one autoregressive model (Chameleon, early DALL-E) |
| Pro | Keeps fine detail | Image/audio become "words": predict them with next-token loss |
| Con | LLM cannot output them directly | Quantisation loses detail |

---

<a id="3-fusion"></a>

# 3. Fusion: Where the Modalities Meet

<a id="early-intermediate-late-fusion"></a>

## 3.1 Early, Intermediate and Late Fusion

| Fusion | What happens | Trade-off | Example |
|---|---|---|---|
| **Early** | Combine raw inputs or low-level features first, one model sees everything together | Learns fine cross-modal detail, needs well-aligned data | Chameleon, Gemini-style native models |
| **Intermediate** | Each modality is encoded, then they interact inside the model (shared tokens or cross-attention) | Strong, but heavier to train | LLaVA, Flamingo, Llama 3.2 Vision |
| **Late** | Each modality has its own model; outputs (scores, labels, entities) are combined at the end | Simple, robust, explainable, works if one input is missing | Ensemble classifiers, multi-sensor fusion systems |

```
Early:          [image + text] ──► one model ──► output
Intermediate:   image ─► enc ─┐
                              ├─► joint transformer ──► output
                text  ─► enc ─┘
Late:           image ─► model A ─► result ─┐
                                            ├─► combine ──► output
                text  ─► model B ─► result ─┘
```

<a id="choosing-a-fusion-strategy"></a>

## 3.2 Choosing a Fusion Strategy

- **Need deep cross-modal reasoning** (what is written on the sign in this photo?) → intermediate or early.
- **Sources arrive separately, may be missing, and every decision must be traceable** → late fusion.
- **Little paired data** → late fusion, or reuse pretrained encoders and train only a small connector.

---

<a id="4-shared-embedding-space"></a>

# 4. Shared Embedding Space: Contrastive Models (CLIP Family)

<a id="how-clip-is-trained"></a>

## 4.1 How CLIP Is Trained

**CLIP** (OpenAI, January 2021) is a **dual encoder**: an image encoder and a text encoder trained together on about **400 million image–caption pairs** from the web.

- In a batch of N pairs, build an N×N similarity matrix (cosine similarity of every image with every caption).
- **Contrastive learning**: pull each photo and its true caption together (the diagonal), and push the N²−N mismatched pairs apart.
- Loss (InfoNCE, symmetric, with temperature τ):

$$
L = -\frac{1}{2N}\sum_{i=1}^{N}\left[\log\frac{e^{s_{ii}/\tau}}{\sum_j e^{s_{ij}/\tau}} + \log\frac{e^{s_{ii}/\tau}}{\sum_j e^{s_{ji}/\tau}}\right]
$$

The result is **one space** where a photo of a ship and the words "cargo ship" land near each other.

It is the same idea as a **bi-encoder** in retrieval (RAG), except the two sides are different modalities.

<a id="zero-shot-and-search"></a>

## 4.2 Zero-shot Classification and Cross-modal Search

- **Zero-shot classification**: embed prompts like "a photo of a {dog, cat, ship}", embed the image, pick the closest prompt. No labelled training examples needed.
- **Text → image search**: embed the query once, nearest-neighbour search over pre-computed image embeddings (vector database).
- **Image → image search**: "find more like this".
- **Building block**: CLIP-style encoders are the "eyes" of most vision-language models (section 5) and guide text-to-image models (section 7).

Limitation: CLIP matches a whole image to a whole caption. It is weak at counting, spatial relations ("left of"), and reading small text.

<a id="after-clip"></a>

## 4.3 After CLIP: ALIGN, SigLIP, ImageBind

| Model | Year | Idea |
|---|---|---|
| ALIGN (Google) | 2021 | Same recipe, 1.8B noisy pairs: scale beats cleaning |
| SigLIP (Google) | 2023 | Sigmoid loss per pair instead of softmax over the batch → cheaper, works with smaller batches; popular VLM vision encoder |
| ImageBind (Meta) | 2023 | Binds six modalities (image/video, text, audio, depth, thermal, IMU motion) into one space using images as the anchor |
| SigLIP 2 | 2025 | Adds captioning and dense (region) objectives, multilingual |

---

<a id="5-vision-language-models"></a>

# 5. Vision-Language Models (Multimodal LLMs)

These are the "ChatGPT with images" models: you give images (or video) plus text, and they answer in text.

<a id="vlm-three-parts"></a>

## 5.1 The Three Parts: Encoder, Projector, LLM

```
image ─► Vision encoder (ViT) ─► patch vectors ─► Projector ─► "image tokens" ─┐
                                                                               ├─► LLM decoder ─► text answer
text  ─► tokenizer ─► text tokens ─────────────────────────────────────────────┘
```

1. **Vision encoder** (usually a pretrained ViT such as CLIP or SigLIP) cuts the image into patches and turns them into vectors.
2. **Projector** (a small network) converts those vectors so they look like word embeddings, the same size as the LLM's hidden dimension.
3. **Language model** (a decoder-only LLM) reads image tokens and text tokens together and generates the answer token by token.

Example: Qwen4 (December 2026) is a model of this kind. It reads text, images and video (2 frames per second, 16×16 patches merged into visual tokens) and replies in text.

<a id="projector-types"></a>

## 5.2 Projector Types

| Projector | How it works | Output tokens | Used in |
|---|---|---|---|
| Linear layer | One matrix multiply | Same as number of patches | LLaVA (v1) |
| 2-layer MLP | Linear → GELU → linear | Same as number of patches | LLaVA-1.5, most open VLMs |
| Q-Former | A small transformer with ~32 learned query vectors that cross-attend to the image | Fixed (e.g., 32) | BLIP-2, InstructBLIP |
| Perceiver resampler | Learned latents cross-attend to image features | Fixed (e.g., 64) | Flamingo, Idefics |
| Patch merging / pixel shuffle | Merge neighbouring 2×2 patches before the MLP | 4× fewer | Qwen2-VL and later, InternVL |

<a id="arch-a-unified-embedding"></a>

## 5.3 Architecture A: Unified Embedding (Decoder-only)

- Image tokens are simply **placed in the input sequence** next to text tokens.
- The LLM itself is unchanged, and self-attention sees everything.
- **LLaVA** (April 2023): CLIP ViT-L/14 + projector + Vicuna. Simple and cheap to train, the most common open-source design (LLaVA, Qwen-VL, InternVL, Molmo, Pixtral, PaliGemma).
- Downside: image tokens use up context length and compute.

<a id="arch-b-cross-attention"></a>

## 5.4 Architecture B: Cross-Attention

- Image features are **not** put in the input sequence. Instead, new **cross-attention layers** are inserted between the LLM's layers, and text tokens attend to image features there (like the encoder-decoder attention in the original Transformer).
- **Flamingo** (DeepMind, 2022): Perceiver resampler + gated cross-attention layers inside a frozen LLM. The gates start at zero, so the LLM begins exactly as before and gradually learns to use vision.
- **Llama 3.2 Vision** (2024): cross-attention adapters, with the text LLM frozen to keep its text skills intact.
- Upside: context window stays free for text, and text ability is preserved. Downside: more complex, more new parameters.

<a id="arch-c-native-early-fusion"></a>

## 5.5 Architecture C: Native Early Fusion

- Every modality is turned into tokens from the start and **one transformer is trained on all of them from scratch** (no bolted-on frozen LLM).
- **Chameleon** (Meta, 2024): images become discrete VQ tokens; the model can read and write interleaved text and images.
- **Gemini** (Google, December 2023) and **GPT-4o** (OpenAI, May 2024) are described as natively multimodal: trained jointly on text, images, audio and video.
- Upside: deepest integration, can output several modalities. Downside: very expensive to train.

<a id="comparing-architectures"></a>

## 5.6 Comparing the Three Architectures

| | A: Unified embedding | B: Cross-attention | C: Native early fusion |
|---|---|---|---|
| Where images enter | Input sequence | Extra attention layers | Input sequence, from pretraining |
| LLM changed? | No (just fine-tuned) | New layers added | Trained from scratch |
| Training cost | Low | Medium | Very high |
| Context cost of images | High | Low | High |
| Output modalities | Text | Text | Text + image/audio possible |
| Examples | LLaVA, Qwen-VL, InternVL | Flamingo, Llama 3.2 Vision | Chameleon, Gemini, GPT-4o |

NVIDIA's NVLM (2024) built all three variants side by side (decoder-only, cross-attention, and a hybrid) and found the decoder-only version best for OCR and reasoning, and cross-attention more efficient for high-resolution images.

<a id="high-resolution-and-video"></a>

## 5.7 High-Resolution Images and Video

A 336×336 input is too small to read a document. Main tricks:

- **Tiling (AnyRes)**: split a large image into crops, encode each, and add a low-resolution thumbnail for global context (LLaVA-NeXT, InternVL).
- **Native dynamic resolution**: encode the image at its real size and aspect ratio, so the token count varies (Qwen2-VL onward). 2D positions are encoded with **M-RoPE** (multimodal rotary positions: time, height, width).
- **Token compression**: merge neighbouring patches, or drop redundant video tokens, to keep the sequence affordable.
- **Video**: sample frames, encode each, add time positions; long videos need aggressive compression.

---

<a id="6-training-a-vlm"></a>

# 6. Training a Vision-Language Model

The standard recipe starts from a **pretrained vision encoder** and a **pretrained LLM**, then trains in stages.

<a id="stage-1-alignment"></a>

## 6.1 Stage 1: Alignment Pretraining

- **Goal**: teach the projector to map image features into the LLM's word space.
- **Data**: millions of image–caption pairs (e.g., LAION, CC3M, COCO, and higher-quality re-captioned data like ShareGPT4V).
- **Trained**: usually only the projector. Encoder and LLM are frozen.
- After this stage the model can describe an image but cannot follow instructions well.

<a id="stage-2-instruction-tuning"></a>

## 6.2 Stage 2: Visual Instruction Tuning

- **Goal**: follow instructions and hold a conversation about images.
- **Data**: (image, question, answer) conversations, plus VQA, OCR, chart, document and grounding datasets. LLaVA generated 158K such conversations with GPT-4 from image captions and boxes.
- **Trained**: projector + LLM (full fine-tuning or LoRA). Often the vision encoder is unfrozen too.

<a id="stage-3-alignment-and-rl"></a>

## 6.3 Stage 3: Preference Alignment and Reasoning RL

- **Preference alignment** (RLHF / DPO): reduce hallucinations and make answers helpful and safe.
- **Reinforcement learning for reasoning** (2025 onward): reward correct final answers on math, chart and science questions so the model learns to "think" step by step over images (e.g., QVQ, Kimi-VL-Thinking).

<a id="what-is-frozen"></a>

## 6.4 What Is Frozen at Each Stage

| Stage | Vision encoder | Projector | LLM |
|---|---|---|---|
| 1. Alignment | Frozen | **Trained** | Frozen |
| 2. Instruction tuning | Frozen or trained | **Trained** | **Trained** (or LoRA) |
| 3. Preference / RL | Usually frozen | Trained | **Trained** |

---

<a id="7-multimodal-generation"></a>

# 7. Multimodal Generation

<a id="evolution-of-image-generation"></a>

## 7.1 Evolution of Image Generation

| Era | Approach | Example |
|---|---|---|
| 2014–2019 | **GANs**: generator vs discriminator | StyleGAN |
| 2021 | **Autoregressive over discrete image tokens** | DALL-E (VQ tokens predicted by a transformer) |
| 2020–2022 | **Diffusion**: learn to remove noise step by step | DDPM, DALL-E 2, Imagen, Stable Diffusion |
| 2023–2024 | **Diffusion Transformers + flow matching** | DiT, Stable Diffusion 3, FLUX, Sora |
| 2024–2026 | **Unified models**: one model understands and generates | Transfusion, Janus, GPT-4o image generation, Gemini image models |

<a id="diffusion-models"></a>

## 7.2 Diffusion Models

- **Forward process** (fixed): add a little Gaussian noise over many steps until the image is pure noise.

$$
x_t = \sqrt{\bar\alpha_t}\,x_0 + \sqrt{1-\bar\alpha_t}\,\epsilon,\quad \epsilon \sim \mathcal{N}(0, I)
$$

- **Reverse process** (learned): a network predicts the noise in $x_t$ so it can be removed step by step.

$$
L = \lVert \epsilon - \epsilon_\theta(x_t, t, c) \rVert^2
$$

  where $c$ is the condition (e.g., the text prompt).
- **Generation**: start from random noise and denoise for 20–50 steps.
- **Classifier-free guidance (CFG)**: run the model with and without the prompt and push the result towards the prompt. A higher guidance scale $w$ follows the prompt more closely, with less variety.

$$
\hat\epsilon = \epsilon_\theta(x_t) + w\,\big(\epsilon_\theta(x_t, c) - \epsilon_\theta(x_t)\big)
$$

<a id="latent-diffusion"></a>

## 7.3 Latent Diffusion and Text Conditioning

**Stable Diffusion** (2022) = latent diffusion:

```
prompt ─► text encoder (CLIP / T5) ─────────────┐ (cross-attention)
noise ─► U-Net denoiser in latent space (×N steps) ─► VAE decoder ─► image
```

- A **VAE** compresses a 512×512×3 image into a 64×64×4 latent, so diffusion runs about 48× cheaper.
- The **text encoder** turns the prompt into vectors; the denoiser reads them through **cross-attention**.
- Add-ons: ControlNet (condition on edges or pose), LoRA (cheap style fine-tuning), inpainting.

<a id="diffusion-transformers"></a>

## 7.4 Diffusion Transformers and Flow Matching

- **DiT** (2022): replace the U-Net with a transformer over latent patches. It scales better with compute.
- **MMDiT** (Stable Diffusion 3, 2024): text and image tokens in one transformer with joint attention, giving better prompt following and text rendering.
- **Flow matching / rectified flow**: instead of many small noise steps, learn a velocity that moves noise to data along a nearly straight path, so fewer sampling steps are needed. Used by SD3 and FLUX (2024).

<a id="video-generation"></a>

## 7.5 Video Generation

- **Sora** (OpenAI, February 2024): a diffusion transformer over **spacetime patches** of compressed video latents.
- **Veo 3** (Google, May 2025): generates video **with synchronised audio** in one pass (native audio-video generation).
- **OmniHuman** (ByteDance, 2025): animates a person from a single photo plus audio (talking or singing video).
- **Gemini Omni** (Google, May 2026): reasons over text, images, audio and video to generate and edit video through conversation.
- Hard parts: keeping objects consistent over time, physics, and the very high compute cost.

<a id="unified-understanding-generation"></a>

## 7.6 Unified Understanding and Generation

The goal is one model that both **reads** and **creates** every modality.

| Approach | Idea | Example |
|---|---|---|
| Discrete tokens | Images as VQ tokens, next-token prediction for everything | Chameleon |
| Hybrid losses | Next-token loss on text + diffusion loss on image patches, one transformer | Transfusion |
| Decoupled encoders | Separate visual encoders for understanding and for generation, one shared LLM | Janus |
| LLM + diffusion head | LLM plans the image; a diffusion decoder renders it | GPT-4o image generation, many 2025–2026 systems |

---

<a id="8-speech-audio-omni"></a>

# 8. Speech, Audio and Omni Models

<a id="cascaded-vs-end-to-end"></a>

## 8.1 Cascaded vs End-to-End Voice

```
Cascaded:    speech ─► ASR (speech-to-text) ─► LLM ─► TTS (text-to-speech) ─► speech
End-to-end:  speech ─► one omni model ─► speech
```

| | Cascaded | End-to-end |
|---|---|---|
| Latency | Higher (3 hops) | Low, real-time conversation |
| Tone, emotion, interruptions | Lost in the text step | Preserved |
| Build and debug | Easy, swap any part | Hard, needs huge paired data |

<a id="whisper"></a>

## 8.2 Speech Recognition: Whisper

- **Whisper** (OpenAI, 2022): an encoder-decoder transformer trained on 680,000 hours of multilingual audio.
- Input is a 30-second log-mel spectrogram; the decoder writes the transcript, and special tokens select the task (transcribe, translate, timestamps, language).
- Its encoder is reused as the "ears" of many audio-LLMs.

<a id="speech-generation"></a>

## 8.3 Speech Generation: Neural Codecs and TTS

- **Neural audio codecs** (SoundStream, EnCodec) turn audio into a few streams of discrete tokens.
- A language model predicts those tokens from text (and a short voice sample), and the codec decoder turns them back into audio. Examples: VALL-E (2023) and most modern TTS and voice-cloning systems.

<a id="omni-models"></a>

## 8.4 Omni Models: Any-to-Any

- **GPT-4o** (May 2024): one model for text, vision and audio, responding to speech in about human conversation time.
- **Qwen2.5-Omni** (March 2025): the **Thinker–Talker** design. The Thinker (LLM) reads text, image, audio and video and produces text; the Talker turns the Thinker's hidden states into speech tokens while it streams.
- **Nemotron 3 Nano Omni** (NVIDIA, April 2026): an open model with vision and audio encoders on a mixture-of-experts LLM, with token reduction for fast inference.

---

<a id="9-vision-language-action"></a>

# 9. Vision-Language-Action Models

Robotics extends a VLM with an **action output**: camera image + instruction ("pick up the red cup") → motor commands.

- **RT-2** (Google DeepMind, 2023): a VLM fine-tuned so actions are written as text tokens.
- **OpenVLA** (2024): an open 7B VLA built on a Llama-based VLM.
- **π0** (Physical Intelligence, 2024): VLM + flow-matching action head for smooth, continuous control.
- The usual recipe is to start from a pretrained VLM, then fine-tune on robot demonstration data.

---

<a id="10-evaluation-and-problems"></a>

# 10. Evaluation and Typical Problems

<a id="benchmarks"></a>

## 10.1 Benchmarks

| Skill | Benchmarks |
|---|---|
| General VQA | VQAv2, GQA, MMBench |
| Expert reasoning (college level) | MMMU, MathVista |
| Documents, charts, OCR | DocVQA, ChartQA, TextVQA, OCRBench |
| Video | Video-MME, MVBench |
| Hallucination | POPE, HallusionBench |
| Retrieval (CLIP-style) | Zero-shot ImageNet accuracy, COCO / Flickr30k recall@K |
| Image generation | FID, CLIP score, human preference (GenEval, arenas) |

<a id="typical-problems"></a>

## 10.2 Typical Problems

1. **Hallucination**: describing objects that are not in the image.
2. **Language dominance**: the model leans on text priors and ignores the image ("bananas are yellow" even when the banana in the photo is green).
3. **Missing or corrupted modality**: one input is absent, blurred or noisy.
4. **Misaligned data**: web captions that do not match their images teach wrong links.
5. **Domain gap**: training data is mostly everyday photos, so radar, infrared, satellite and medical images work poorly without specialised models.
6. **Fine-grained weakness**: counting, spatial relations, small text.
7. **Cost**: images and video take many tokens, so high resolution and long video are slow.

---

<a id="11-applying-multimodal-ai"></a>

# 11. Applying Multimodal AI in Real Systems

<a id="fusing-intelligence-sources"></a>

## 11.1 Fusing Multiple Intelligence Sources

In multi-source intelligence (multi-INT) systems that link who, where and when, fusion is mostly **late fusion**:

- Each source (imagery, signals, documents, reports) is processed separately.
- The results meet at the **entity** and in a **knowledge graph**, each with **provenance** (where it came from, when, and how confident).
- This keeps every link explainable and tolerates a missing source.

<a id="where-multimodal-models-help"></a>

## 11.2 Where Multimodal Models Help

- **Search** imagery with a text query or an example image ("find vessels like this"): CLIP-style embeddings.
- **Read** scanned documents, forms and charts: VLM OCR and extraction.
- **Caption** and tag images and video to make them searchable.

A model's description of an image is a **signal, not a fact**. It needs the same source-and-verify rule as any LLM output.

<a id="interview-line"></a>

## 11.3 Interview Line

> "I'd fuse late, at the entity level with provenance, and use multimodal models for retrieval and extraction, not as the final decision-maker."

---

<a id="12-timeline"></a>

# 12. Timeline of Multimodal Models

| Date | Model | Why it matters |
|---|---|---|
| Oct 2020 | ViT (Google) | Images as patch tokens; transformers for vision |
| Jan 2021 | CLIP (OpenAI) | Shared image–text space, zero-shot classification |
| Jan 2021 | DALL-E (OpenAI) | Early text-to-image with a transformer over image tokens |
| Apr 2022 | DALL-E 2 (OpenAI) | CLIP + diffusion text-to-image |
| Apr 2022 | Flamingo (DeepMind) | Cross-attention VLM, few-shot image + text |
| Aug 2022 | Stable Diffusion | Open latent diffusion |
| Sep 2022 | Whisper (OpenAI) | Robust multilingual speech recognition |
| Jan 2023 | BLIP-2 (Salesforce) | Q-Former connects frozen encoder and frozen LLM |
| Mar 2023 | GPT-4 (OpenAI) | Image input announced (released as GPT-4V, Sep 2023) |
| Apr 2023 | LLaVA | Simple open VLM recipe: encoder + projector + LLM |
| May 2023 | ImageBind (Meta) | Six modalities in one space |
| Dec 2023 | Gemini (Google) | Natively multimodal: text, image, audio, video, code |
| Feb 2024 | Sora (OpenAI, preview) | Diffusion transformer for video |
| Mar 2024 | Claude 3 (Anthropic) | Vision across the model family |
| May 2024 | GPT-4o (OpenAI) | Real-time omni model: text, vision, audio |
| May 2024 | Chameleon (Meta) | Early-fusion mixed-modal generation |
| Jun 2024 | Claude 3.5 Sonnet (Anthropic) | Stronger vision and reasoning |
| Jul 2024 | GPT-4o mini (OpenAI) | Small, cheap multimodal model |
| Sep 2024 | Llama 3.2 Vision, Qwen2-VL, Molmo, NVLM | Strong open VLMs; dynamic resolution |
| Feb 2025 | OmniHuman (ByteDance) | Human video from one image + audio |
| Mar 2025 | Qwen2.5-Omni; GPT-4o image generation | Thinker–Talker omni model; unified generation in a chat model |
| May 2025 | Veo 3 (Google) | Video with native synchronised audio |
| Apr 2026 | Nemotron 3 Nano Omni (NVIDIA) | Open omni model with audio, vision, video |
| May 2026 | Gemini Omni (Google) | Conversational video generation and editing from any input |
| Dec 2026 | Qwen4-35B-A3B (Alibaba) | Open MoE model, natively multimodal input (text, image, video), 1M context |

Trend: separate models → bolted-together models (encoder + LLM) → **native omni models** that read and generate every modality.

---

<a id="13-summary"></a>

# 13. Summary: The End-to-End Picture

```
           ┌─────────── Encoders (section 2) ───────────┐
text  ───► tokenizer ─┐
image ───► ViT ───────┤
audio ───► spectrogram encoder ─┼──► align / fuse (sections 3–5) ──► LLM backbone ──► decoders (section 7–8)
video ───► frames + ViT ────────┘          │                                  │
                                    CLIP space for search             text / image / video / speech
```

1. **Encode** each modality into vectors (ViT patches, spectrogram frames, text tokens).
2. **Align** them: contrastive training (CLIP) gives a shared space for search and zero-shot.
3. **Fuse** them: early, intermediate or late; VLMs project image tokens into the LLM.
4. **Train in stages**: alignment → instruction tuning → preference / RL.
5. **Generate** other modalities with diffusion, flow matching, or discrete tokens.
6. **Go omni**: one model that listens, sees, speaks and draws in real time.
7. **Verify**: model outputs about images are signals that need provenance and checking.

---

<a id="14-sources"></a>

# 14. Sources and Further Reading

- Sebastian Raschka, "Understanding Multimodal LLMs" (2024): https://sebastianraschka.com/blog/2024/understanding-multimodal-llms.html
- Hugging Face, "Vision Language Models (Better, faster, stronger)" (2025): https://huggingface.co/blog/vlms-2025
- Chip Huyen, "Multimodality and Large Multimodal Models (LMMs)" (2023): https://huyenchip.com/2023/10/10/multimodal.html
- Lilian Weng, "Generalized Visual Language Models" (2022): https://lilianweng.github.io/posts/2022-06-09-vlm/
- Lilian Weng, "What are Diffusion Models?" (2021): https://lilianweng.github.io/posts/2021-07-11-diffusion-models/
- NVLM paper (decoder vs cross-attention comparison): https://arxiv.org/abs/2409.11402
- Nemotron 3 Nano Omni report (2026): https://arxiv.org/abs/2604.24954
- Papers: ViT (2010.11929), CLIP (2103.00020), Flamingo (2204.14198), BLIP-2 (2301.12597), LLaVA (2304.08485), Latent Diffusion (2112.10752), DiT (2212.09748), Whisper (2212.04356), Chameleon (2405.09818), Transfusion (2408.11039), Qwen2.5-Omni (2503.20215)
- Video: Umar Jamil, "Coding a Multimodal (Vision) Language Model from scratch" (PaliGemma walkthrough, YouTube)
- Baltrušaitis, Ahuja, Morency, "Multimodal Machine Learning: A Survey and Taxonomy" (2018)
