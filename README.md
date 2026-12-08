# ShapeShifter
Repository for the paper [ShapeShifter: Cross-Model Fast Reconfiguration For In-network ML Classification](https://dl.acm.org/doi/abs/10.1145/3856975), published at CoNEXT 2026.

## Repository Structure
- [``datasets``](./datasets/) contains the dataset we used for our evaluations.
- [``models``](./models/) contains pretrained ML models that can be used to verify the functionality of ShapeShifter.
- [``software``](./software/) contains code, scripts, and instructions for running ShapeShifter on the Tofino model.
- [``hardware``](./hardware/) contains code, scripts and instructions for running ShapeShifter on actual Tofino 2 hardware.
- [``notebooks``](./notebooks/) contains the Jupyter notebooks and other necessary files that we use for artifact evaluation and for quick result reproduction.
- [``utils``](./utils/) contains necessary files and Python scripts to execute the scripts and notebooks in this repository.

## Contact
If you are interested in our work, we welcome you to contact us via [yqx8es@virginia.edu](yqx8es@virginia.edu).

##  Citation
If you are interested in citing our work, please use the BibTex below
```
@article{10.1145/3856975,
author = {Zhu, Di and Chen, Jianxi and Kim, Hyojoon},
title = {ShapeShifter: Cross-Model Fast Reconfiguration for In-network ML Classification},
year = {2026},
issue_date = {December 2026},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
volume = {4},
number = {CoNEXT4},
url = {https://doi.org/10.1145/3856975},
doi = {10.1145/3856975},
journal = {Proc. ACM Netw.},
month = nov,
articleno = {61},
numpages = {24}
}
```

## License
This work is licensed under APACHE 2.0. Please see [LICENSE](./LICENSE) for more information.
