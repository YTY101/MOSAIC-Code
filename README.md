> **Code, Benchmark and Checkpoints are being prepared and will be released soon. Please stay tuned!**

<h2 align="center">MOSAIC: Benchmarking Late-Bound Robotic Manipulation</h2>

<p align="center">
  <a href="https://yty101.github.io/">Tingyi Yang</a><sup>1,2,*</sup> &nbsp;
  <a href="https://zyinghua.github.io/">Yinghua Zhou</a><sup>1,3,*</sup> &nbsp;
  <a href="https://openreview.net/profile?id=~Hao_Gu10">Hao Gu</a><sup>1,*</sup> &nbsp;
  <a href="https://www.linkedin.com/in/hao-dong-711324309/">Hao Dong</a><sup>1</sup> &nbsp;
  <a href="https://maulikb.com/">Maulik Bhatt</a><sup>4</sup> &nbsp;
  <a href="https://www.linkedin.com/in/thang-vu-599784109/">Thang Vu</a><sup>4</sup><br>
  <a href="https://www.linkedin.com/in/cochoa0x1">Charles Ochoa</a><sup>5</sup> &nbsp;
  <a href="https://rowanmcallister.github.io/">Rowan McAllister</a><sup>5</sup> &nbsp;
  <a href="https://ivasiljevic.github.io/">Igor Vasiljevic</a><sup>5</sup> &nbsp;
  <a href="https://vitorguizilini.github.io/">Vitor Guizilini</a><sup>5,†</sup> &nbsp;
  <a href="https://junjieye.com/">Junjie Ye</a><sup>1,†</sup> &nbsp;
  <a href="https://yuewang.xyz/">Yue Wang</a><sup>1,†</sup>
</p>

<p align="center">
  <sup>1</sup> USC Physical Superintelligence Lab &nbsp; · &nbsp;
  <sup>2</sup> Fudan University &nbsp; · &nbsp;
  <sup>3</sup> Brown University<br>
  <sup>4</sup> Woven by Toyota &nbsp; · &nbsp;
  <sup>5</sup> Toyota Research Institute<br>
  <sup>*</sup> Equal contribution &nbsp; · &nbsp; <sup>†</sup> Equal advising
</p>

<p align="center">
  <a href="https://yty101.github.io/mosaic/"><img src="https://img.shields.io/badge/Project-Page-1769aa?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Project Page"></a>
  <a href="https://arxiv.org/abs/2612.27226"><img src="https://img.shields.io/badge/arXiv-2612.27226-b31b1b?style=for-the-badge&amp;logo=arxiv&amp;logoColor=white" alt="arXiv: 2612.27226"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge" alt="License: Apache 2.0"></a>
</p>

## Abstract

Humans often experience daily events without knowing which details a later request will need. Motivated by this, we formulate *late-bound manipulation*, where a robot collects experience before receiving its task instruction. In this setting, the current observation alone is insufficient, and only a task-dependent part of history is useful. Existing memory policies typically process the full history, yet *more history is not better*. Irrelevant past events distract execution while driving up GPU memory use and latency. To this end, prior methods commonly compress the entire history, which is lossy and drops fine details before the task is known. To study this problem, we introduce **MOSAIC**, a benchmark that pairs a shared history and starting state with different later instructions, along with ground-truth annotations of the relevant events. We further introduce ReWAM, a sparse-retrieval framework for world–action modeling, with three baselines (ReWAM-Native, ReWAM-Sup, and ReWAM-Agent). Each baseline retains detailed visual history in memory and reads a few task-relevant chunks at inference. Experiments show that full-history conditioning works for simple tasks, whereas temporal and relational tasks benefit from selective recall. Controlled interventions further separate failures in finding past evidence from failures in using it, while sparse access keeps inference latency nearly constant over long histories.

![One shared history branches into three instructions, each asking the robot to reproduce a different colored block’s route.](assets/late-bound.png)

## MOSAIC Benchmark

MOSAIC evaluates late-bound manipulation across seven tasks by pairing each interaction history with multiple subsequent instructions. Varying the instruction changes the relevant historical evidence and the required manipulation while keeping the history and execution-start state fixed. Query-specific keyframe annotations support direct evaluation of evidence retrieval and controlled interventions to assess how the selected evidence affects manipulation success.

![The seven MOSAIC tasks include two Store and Retrieve Blocks settings, Replay Block Trajectory, Return to K-th Light, Audit Tote History, Calibrate Relay Routes, and Scan and Retrieve Parcels.](assets/mosaic-tasks.png)

## ReWAM

ReWAM retains detailed visual features and compact register tokens for each chunk of history. Once the instruction arrives, the model scores the registers to select which chunks to read in detail. It combines those details with global registers and recent observations to predict video and actions jointly.

![ReWAM architecture showing how instruction-conditioned retrieval combines global registers, selected historical detail, and recent context for video and action prediction.](assets/framework.png)

## Citation

```bibtex
@misc{yang2026mosaicbenchmarkinglateboundrobotic,
  title = {MOSAIC: Benchmarking Late-Bound Robotic Manipulation},
  author = {Tingyi Yang and Yinghua Zhou and Hao Gu and Hao Dong and
            Maulik Bhatt and Thang Vu and Charles Ochoa and Rowan McAllister and
            Igor Vasiljevic and Vitor Guizilini and Junjie Ye and Yue Wang},
  year = {2026},
  eprint = {2612.27226},
  archivePrefix = {arXiv},
  primaryClass = {cs.RO},
  url = {https://arxiv.org/abs/2612.27226}
}
```

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their original licenses.
