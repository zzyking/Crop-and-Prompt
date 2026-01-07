## Crop-and-Prompt for Qwen-VL

>Code repository for [Crop-and-Prompt: Multi-Grained Prompting for Fine-Grained Visual-Language Understanding](https://ieeexplore.ieee.org/abstract/document/11182630), accepted by CAIBDA 2025. This repo is adapted from the [Qwen-VL](https://github.com/QwenLM/Qwen-VL) repository.

**Crop-and-Prompt** is a multi-image prompting method aiming at improving VLMs' performance on fine-grained perception tasks. It requires no pretraining or fine-tuning, and is portable on VLMs with support for multi-image inputs.

The Crop-and-Prompt module consists of two main components: a **cropping** mechanism and a **prompting** mechanism. The cropping mechanism is responsible for extracting fine-grained visual information from the input image by cropping an image into several crops of the same size, while the prompting mechanism is used to provide multiple views of the input image to the LVLM through a designed prompt structure that integrates the original image, cropped patches and textual prompts. The Crop-and-Prompt module is parameter-free and can be easily integrated into different existing LVLMs without additional computational cost.

The structure of the designed prompt:
<p align="center">
    <img src="assets/prompt_structure.png" />
<p>

The evaluation scripts can be found [here](eval_mm/README.md).

See <a href="README_Qwen.md">README_Qwen</a> for more information.

## Citation
```bibtex
@INPROCEEDINGS{11182630,
  author={Zang, Zeyuan and Wang, Hanzi},
  booktitle={2025 5th International Conference on Artificial Intelligence, Big Data and Algorithms (CAIBDA)}, 
  title={Crop-and-Prompt: Multi-Grained Prompting for Fine-Grained Visual-Language Understanding}, 
  year={2025},
  volume={},
  number={},
  pages={1638-1643},
  keywords={Visualization;Image coding;Computational modeling;Big Data;Benchmark testing;Data models;Cognition;Computational efficiency;Artificial intelligence;Visual perception;Vision-Language Models;Fine-Grained Perception;Multi-Grained Prompting},
  doi={10.1109/CAIBDA65784.2025.11182630}}
```
