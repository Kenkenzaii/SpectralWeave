<div align="center">

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="640" alt="SpectralWeave">
  </picture>
</p>

<h3>A Shared Spectral Framework for Native 4D Mesh Generation</h3>

<p>
  <a href="https://scholars.cityu.edu.hk/en/persons/kdliu2/">Kendong Liu</a> &nbsp;·&nbsp;
  <a href="https://yaoyx689.github.io/">Yuxin Yao</a> &nbsp;·&nbsp;
  <a href="https://sites.google.com/site/junhuihoushomepage/">Junhui Hou</a>
  <br>
  City University of Hong Kong
  <br>
  <b>ICLR 2027</b>
</p>

<p>
  <a href="https://anoymouscell.github.io/spectralweave/">Project Page</a> &nbsp;|&nbsp;
  <a href="https://openreview.net/forum?id=eyBA3tXjI0">Paper</a> &nbsp;|&nbsp;
  Code (coming soon)
</p>

<br>

<img src="assets/demo.webp" width="100%" alt="Unrigged human and animal meshes animated by SpectralWeave from text prompts">

<sub>One prompt per row, six different unrigged meshes. Every mesh keeps its own topology.</sub>

</div>

<br>

**SpectralWeave** animates an unrigged mesh directly from a text prompt. Motion is represented as Laplacian coefficient trajectories, and the bases of different meshes are aligned into one shared coordinate system, so motion is learned across identities and decoded on the original vertices.

## Code

**Coming soon.** We are cleaning up the code and will release it in this repository.

## Method

<img src="assets/pipeline.webp" width="100%" alt="SpectralWeave pipeline: shared coordinate construction, then 4D motion generation">

## Citation

```bibtex
@inproceedings{liu2027spectralweave,
  title     = {{SpectralWeave}: A Shared Spectral Framework for Native {4D} Mesh Generation},
  author    = {Kendong Liu and Yuxin Yao and Junhui Hou},
  booktitle = {The Fifteenth International Conference on Learning Representations},
  year      = {2027},
  url       = {https://openreview.net/forum?id=eyBA3tXjI0}
}
```
