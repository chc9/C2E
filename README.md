
# Deep Feature Matching between CAD Drawings and Part Photographs Enables Generalizable Metrology Automation
Code for the paper "Deep Feature Matching between CAD Drawings and Part Photographs Enables Generalizable Metrology Automation."

Dimensional metrology is central to manufacturing quality, yet most measurement methods rely on manual human effort to set up and conduct inspection. This repository implements **CAD Correspondence & Evaluation (C2E)**, a three step workflow that automatically identifies each dimension callout in a CAD drawing and extracts those measurements from photos of produced parts. C2E is tested for 2200 measurements across ten part designs and four manufacturing processes.

## Workflow
<img src="data/Figs/overview.png" alt="Workflow" width="800">

## How C2E Works
<img src="data/Figs/details.png" alt="Details" width="800">

## Repository Contents

NOTE: This repo is a research reference, not a plug-and-play package. You will need to download the full dataset at link, and edit the appropriate paths to each CAD and image. 

Source contains the three modules: CAD Interpretation, CAD-Image Association, and Feature Measurement.
Data contains images and CAD drawings as DXF. The Target.ipynb runs the full pipeline for the Target design.

The user may modify the Target notebook to run each module individually.
The user may add additional capabilities such as custom feature extractors to Feature Measurement, or custom trained feature matchers to CAD-Image Association. 

## Citation

If you use this code or dataset, please cite the paper (citation to be added):

```bibtex
@article{conway_C2E,
  title   = {Deep Feature Matching between CAD Drawings and Part Photographs Enables Generalizable Metrology Automation},
  author  = {Conway, Christopher H. and Ji, Eric and Zheng, Weixuan and Kabir, Hossein and Bimrose, Miles V. and Ferreira, Placid and Do, Minh N. and
             Tawfick, Sameh and King, William P.},
  year    = {2026}
}
```


