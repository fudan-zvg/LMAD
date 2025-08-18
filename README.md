# LMAD
### [[Paper]](https://arxiv.org/abs/XXXX)

> [**LMAD: Integrated End-to-End Vision-Language Model for Explainable Autonomous Driving**](https://arxiv.org/abs/XXXX)            
> Nan Song, [Bozhou Zhang](https://zbozhou.github.io/), [Xiatian Zhu](https://surrey-uplab.github.io/), Jiankang Deng, [Li Zhang](https://lzrobots.github.io)  
> **arXiv 2025**

## Abstract
Large vision-language models (VLMs) have shown promising capabilities in scene understanding, enhancing the explainability of driving behaviors and interactivity with users. Existing methods primarily fine-tune VLMs on on-board multi-view images and scene reasoning text, but this approach often lacks the holistic and nuanced scene recognition and powerful spatial awareness required for autonomous driving, especially in complex situations. To address this gap, we propose a novel vision-language framework tailored for autonomous driving, called LMAD. Our framework emulates modern end-to-end driving paradigms by incorporating comprehensive scene understanding and a task-specialized structure with VLMs. In particular, we introduce preliminary scene interaction and specialized expert adapters within the same driving task structure, which better align VLMs with autonomous driving scenarios. Furthermore, our approach is designed to be fully compatible with existing VLMs while seamlessly integrating with planning-oriented driving systems. Extensive experiments on the DriveLM and nuScenes-QA datasets demonstrate that LMAD significantly boosts the performance of existing VLMs on driving reasoning tasks,setting a new standard in explainable autonomous driving.

## Pipeline
<div align="center">
  <img src="assets/main.png"/>
</div><br/>

## News
- 2025.08, the paper is released on arXiv, and the code will be made publicly available upon acceptance.

## BibTeX
```bibtex
@article{song2025lmad,
 title={LMAD: Integrated End-to-End Vision-Language Model for Explainable Autonomous Driving},
 author={Song, Nan and Zhang, Bozhou and Zhu, Xiatian and Deng, Jiankang and Zhang, Li},
 journal={arXiv preprint},
 year={2025},
}
```
