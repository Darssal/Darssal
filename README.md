# Hi, I'm Hushuang Shen

I'm a Data Science and Big Data Technology undergraduate at China University of Petroleum (Beijing), expected to graduate in 2027 (rank 3/94, Sep 2026). In 2027 I'll begin postgraduate study in Computer Science and Technology at the University of Chinese Academy of Sciences and the Institute of Computing Technology (UCAS / ICT).

I study multimodal LLMs for domain-specific tasks and persistent retrieval in long-context agents. I've published several SCI-indexed papers.

[Academic homepage](https://darssal.github.io/) · [CV](https://darssal.github.io/cv.html) · [Personal page](https://darssal.github.io/anime/)

## Research & code

- **[Persistent Retrieval in Hierarchical Memory Systems for Long-Context Agents: A Controlled Evaluation](https://doi.org/10.1109/SMC63593.2026.11788607)**<br>
  **Hushuang Shen\***, Yuan Wang\* · *IEEE SMC 2026*, pp. 3171–3176 (published Oct 2026).<br>
  A controlled evaluation of five memory configurations on LoCoMo, LongBench v2 and LongMemEval. Under the evidence-scarce protocol, L0+L2 achieved an average absolute score gain of 0.103 over the current-turn organization baseline.<br>
  [MemLab](https://github.com/Darssal/MemLab) · [IEEE Xplore](https://ieeexplore.ieee.org/document/11788607/) · [Conference program](https://conf.papercept.net/conferences/conferences/SMC26/program/SMC26_ContentListWeb_3.html#tua16_05)

- **[Two-Stage Recruitment Text Labeling via Lexicon-Guided Routing and Retrieval-Augmented Large Language Models](https://doi.org/10.3791/70153)**<br>
  **Hushuang Shen**, Yuan Wang · *Journal of Visualized Experiments*, (231), e70153 (published May 2026).<br>
  Uses lexicons to triage recruitment text and sends only dual-domain matches to RAG. The study reports 98.47% accuracy on 3,000 manually verified records.<br>
  [Classification baseline](https://github.com/Darssal/Recruitment-Text-Classification) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/42184252/)

- **[FracLogGPT: A Multimodal Large Language Model for Fracture Interpretation in Imaging Logging](https://doi.org/10.3390/electronics15010127)**<br>
  **Hushuang Shen**, Ang Li, Liyan Zhang, Xiangxiang Liu · *Electronics*, 15(1), 127 (2026 issue, published online Dec 2025).<br>
  Adapts Qwen2.5-VL-7B to imaging-log fracture interpretation through DAPT, LoRA SFT and DPO. The paper reports a Count-F1 of 0.70 for fracture-count classification on an independent test set.<br>
  [FracLogGPT-Lite](https://github.com/Darssal/FracLogGPT-Lite) · [Publisher](https://www.mdpi.com/2079-9292/15/1/127)

\* Equal contribution.

## Research experience

- **Temporal Transformer for cross-well generalization in well-log prediction** — ongoing national undergraduate innovation project (planned Jun 2026–Jun 2027).
- **Formation information processing with joint spatiotemporal attention and multimodal LLMs** — completed national undergraduate innovation project (Sep 2026). As a team member, I worked on web development, geological data loading and visualization, and multimodal fracture-recognition experiments.

<details>
<summary>Notes on the public code</summary>

The repositories contain selected implementations, synthetic examples and offline checks. FracLogGPT-Lite uses a separate 4B experimental configuration. The paper evaluates a 7B model. MemLab's public validation covers offline memory and retrieval checks only. The full benchmark evaluation remains outside the scope of those checks. The recruitment repository provides a character-level TF-IDF and random forest baseline, an optional BERT baseline and an HTTP adapter. The complete lexicon-routing and RAG pipeline is outside the public baseline's implementation.

Training is orchestrated with ms-swift, using Transformers and PEFT for models and adapters. MemLab's DeerFlow integration retains its upstream attribution to [ByteDance / DeerFlow](https://github.com/bytedance/deer-flow). See the [research code index](https://github.com/Darssal/Research-Code-Collection) and [engineering notes](https://github.com/Darssal/Research-Code-Collection/blob/main/docs/ENGINEERING_NOTES.md) for implementation details, provenance and validation scope.

</details>
