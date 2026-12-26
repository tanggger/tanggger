# Hi, I'm Zixuan Tang 👋

Senior undergraduate in Computer Science at **Beihang University**, and an incoming
direct-PhD student (starting Sept 2027) in Prof. Wenge Rong's group.

My research interests lie in **natural language processing, information retrieval,
LLM interpretability, and AI agents**. I am particularly interested in understanding
*why* retrieval and language models behave the way they do, and in building agents
that can be evaluated and trusted.

## 🔬 Current Research

- **Debiasing dense retrieval with sparse autoencoders** (undergraduate thesis):
  I train a sparse autoencoder on top of a frozen dense retriever to identify
  features associated with document-source bias, and suppress those features at
  inference time to debias retrieval results. The main experiments show clear
  debiasing effects; improving retrieval quality (NDCG) further is ongoing work.
  Code will be released after paper submission / thesis defense.

## 📌 Selected Projects

- [transformer-from-scratch](https://github.com/tanggger/transformer-from-scratch) —
  A complete Encoder-Decoder Transformer written from scratch in PyTorch, without
  `nn.Transformer` or fused attention APIs, with terminal visualization of the
  forward pass and attention heatmaps.
- [digit-denoising](https://github.com/tanggger/digit-denoising) — Handwritten digit
  image denoising with a NAFNet-based CascadedGaze network; I designed the data
  augmentation pipeline (geometric transforms, stroke occlusion, darkening).
  Weighted PSNR/SSIM score: 9.5001/10.
- [BUAA_Compiler](https://github.com/tanggger/BUAA_Compiler) — A SysY compiler
  implemented in Java for Beihang's compiler course.

## 🏆 Highlights

- First Prize, Capital Challenge Cup (首都挑战杯) — lead author, intelligent
  agents for UAV swarm ad-hoc network communication
- Lanqiao Cup, Third Prize; awards in mathematics competitions

## 🛠️ Tech Stack

- **Languages:** Python, Java, C/C++
- **ML / NLP:** PyTorch, Transformers, sparse autoencoders (SAE), dense retrieval
- **Tools:** Git, Linux, LaTeX

## 📫 Contact

- GitHub: [@tanggger](https://github.com/tanggger)
- Blog: https://tanggger.github.io

> Looking for research internship opportunities in retrieval, LLM evaluation /
> interpretability, and agents (Beijing / remote, available through Aug 2027).
