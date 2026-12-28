# An Empirical Study of Safetensors' Usage Trends and Developers’ Perceptions

This repository contains the source code for the paper: 

> Casey, B., Damian, K., Cotaj, A., & Santos, J. C. (2026). An empirical study of safetensors’ usage trends and developers’ perceptions. Journal of Systems and Software, 113163. 

## Citation
```latex
@article{casey2027empirical,
  title = {An empirical study of safetensors’ usage trends and developers’ perceptions},
  author = {Beatrice Casey and Kaia Damian and Andrew Cotaj and Joanna C.S. Santos},
  journal = {Journal of Systems and Software},
  volume = {245},
  pages = {113163},
  year = {2027},
  issn = {0164-1212},
  doi = {https://doi.org/10.1016/j.jss.2026.113163},
  url = {https://www.sciencedirect.com/science/article/pii/S0164121226003961}  
}
```

## Abstract

Developers are sharing pre-trained Machine Learning (ML) models through a variety of model sharing platforms, such as Hugging Face, in an effort to make ML development more collaborative. To share the models, they must first be serialized. While there are many methods of serialization in Python, most of them are unsafe due to their ability to serialize and execute arbitrary code. To tame this insecurity, Hugging Face released safetensors as a way to mitigate the threats posed by unsafe serialization formats. In this context, this paper investigates developers’ shifts towards using safetensors on Hugging Face in an effort to understand security practices in the ML development community, as well as how developers react to new methods of serialization. Our results find that more developers are adopting safetensors, and many safetensors adoptions were made by automated conversions of existing models by Hugging Face’s conversion tool. We also found, however, that most of the conversion tool’s pull requests remain unmerged, and that while many developers are facing issues with using safetensors, they are eager to learn about and adapt the format.

## Repository Structure

This project contains five main folders

- **assets**: Folder for storing figures relating to the paper
- **data**: Folder for storing data files.
- **results**: Folder for storing the paper's results.
- **scripts**: Folder for storing scripts used to generate/analyze the results.  This folder contains the following sub-folders:
  - **bot**: scripts relating to getting data about the safetensors convert bot
  - **crc**: scripts to deploy runs to the center for computing resource
  - **github**: scripts relating to getting data from GitHub.
  - **hotfixes**: scripts to make some adjustments to data files (like merging CSV files, etc).
  - **notebooks**: Jupyter notebooks for analyzing the results and generating images
  - **stackoverflow**: scripts relating to getting data from StackOverflow.
- **tests**: Folder for storing unit tests (test the scripts).

The following figure shows the methodology and linked artifacts of this project:

![alt text](./assets/MethodArtifacts.png)

## Replicating Experiments
For further information regarding how to run the scripts, please see the [README.md](./scripts/README.md) under the scripts directory.
