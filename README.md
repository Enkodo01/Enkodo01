# Victor Davillé

M.Sc. in Computer Engineering from TELECOM Nancy (2026), including an Erasmus exchange at Politecnico di Milano. I am looking for a PhD position in machine learning. Until August 2026 I was an R&D AI intern at TotalEnergies OneTech, working on probabilistic generative models for spatio-temporal forecasting.

**Research interests:** generative models (diffusion, flow matching, language models), representation and self-supervised learning, and deep learning for vision and spatio-temporal data.

**Featured work** (pinned below):

- **[wikilm](https://github.com/Enkodo01/wikilm)**: small language models trained from scratch on English Wikipedia, in plain PyTorch. Ablations of RoPE, SwiGLU, RMSNorm, GQA and the Muon optimizer, the cost of repeating data, and fact recall against how often each fact appears in the training text. The final 100M model ([Hugging Face](https://huggingface.co/Enkodo01/wikilm-100m)) reaches 0.881 bits per byte on held-out Wikipedia, against 1.094 for GPT-2 124M, which is still ahead on all five zero-shot benchmarks.
- **[brain_tumor_detection](https://github.com/Enkodo01/brain_tumor_detection)**: brain MRI classification and segmentation, each over 3 seeds. 514 of the 1,600 test images of a popular Kaggle dataset are copies of training images, and an auxiliary segmentation head gives no clear calibration gain.
- **[he-subtype-classifier](https://github.com/Enkodo01/he-subtype-classifier)**: breast cancer molecular subtypes from H&E images, on 581 images of a course challenge. Over 5 held-out splits, EfficientNet-B0 reaches a macro-F1 of 0.32 ± 0.07 (chance: 0.24), so the task is hard with this little data. Includes a ViT-B/16 written by hand that gives the same logits as torchvision's with the same weights.
- **[PacMan-Deep-Q-Network](https://github.com/Enkodo01/PacMan-Deep-Q-Network)**: Pac-Man with the level 1 arcade ghost rules, and DQNs that learn from the games of a search-based planner (DQfD). Trained on the default maze, the DQN wins all 50 benchmark games there. Trained on 501 mazes, it wins 78% of its games on new mazes from the same generator (tabular Q-learning: 67%), but none on a hand-made maze.

---

Paris, France · [LinkedIn](https://www.linkedin.com/in/victor-daville/) · victor.daville1@gmail.com
