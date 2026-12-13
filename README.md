# [ICML 2026] Crowd4D: Scene-Aware Monocular 4D Crowd Reconstruction

**[Hongbo Kang](https://khb1698.github.io/)**, **[Tianyi Zhou](#)**, **[Qingyang Yang](#)**, **[Hongwei Wen](#)**, **[Jing Huang](#)**, **[Yu-Kun Lai](https://yukunlai.github.io/)**, **[Kun Li](http://cic.tju.edu.cn/faculty/likun/)**<sup>🌟</sup>

🌟Corresponding Author

📄 **[Paper](https://proceedings.mlr.press/v306/kang26s.html)** | 🎤 **[ICML](https://icml.cc/virtual/2026/poster/65335)** | 🌍 **[Project Page](https://cic.tju.edu.cn/faculty/likun/projects/Crowd4D/)** | 💻 **[Code](https://github.com/KHB1698/Crowd4D)**

![Crowd4D Teaser](assets/Crowd4D.png)

---

## 📰 News

- **2026-05:** Paper accepted to ICML 2026! Code will be released soon.

---

## 📌 Features

- **Scene-Aware Reconstruction** – Joint optimization of crowd and scene from monocular video, handling complex, non-planar terrain.
- **Human-Scene Interaction Proxy (HSIP)** – A compact intermediate representation built on Scene Interaction Point Cloud (SIPC) and Scene Interaction Surface (SIS) that provides temporally stable geometric anchors.
- **Crowd Structural Coherence Regularization (CSCR)** – Enforces soft temporal consistency on pairwise relative displacements within local crowd neighborhoods, improving robustness under occlusions.
- **Multi-Stage Optimization** – Progressively refines global scale, root positions, articulated poses, and motion dynamics for stable and accurate results.

---

## 📖 Citation

If you find Crowd4D useful for your research, please cite:

```bibtex
@inproceedings{kang2026crowd4d,
  title = {{Crowd4D}: Scene-Aware Monocular {4D} Crowd Reconstruction},
  author = {Kang, Hongbo and Zhou, Tianyi and Yang, Qingyang and Wen, Hongwei and Huang, Jing and Lai, Yu-Kun and Li, Kun},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  pages = {55801--55813},
  year = {2026},
  volume = {306},
  series = {Proceedings of Machine Learning Research},
  publisher = {PMLR},
  url = {https://proceedings.mlr.press/v306/kang26s.html}
}
```

If you find our related work DyCrowd useful, please cite:

```bibtex
@article{wen2025dycrowd,
  author = {Hao Wen, Hongbo Kang, Jian Ma, Jing Huang, Yuanwang Yang, Haozhe Lin, Yu-Kun Lai and Kun Li},
  title = {DyCrowd: Towards Dynamic Crowd Reconstruction from a Large-scene Video},
  journal = {IEEE Transactions on Pattern Analysis and Machine Intelligence},
  year={2025}
}
```

---

## 📄 License

This project is released under the MIT License.
