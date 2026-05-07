# CSnake: Detecting Self-Sustaining Cascading Failure via Causal Stitching of Fault Propagations

This repository is an index to all the research artifacts of our EuroSys paper. We are actively working on open-sourcing all the relevant code and tool patches.

## Table of Contents

* [Artifact Evaluation Repo](https://github.com/Purdue-PFL/CSnake-AE) contains a proof-of-concept implementation of CSnake for the artifact evaluation process.
* Assertion bypassed JUnit libraries: [4.13.2](https://github.com/Purdue-PFL/junit4-noassert/tree/4.13.2), [5.8.2](https://github.com/Purdue-PFL/junit5-noassert/tree/5.8.2), [5.10.1](https://github.com/Purdue-PFL/junit5-noassert/tree/5.10.1)
* "Dummy" JUnit libraries that skip the test execution (for extracting internal JUnit test names): [4.13.2](https://github.com/Purdue-PFL/junit4-dummy), [5.10.1](https://github.com/Purdue-PFL/junit5-dummy/tree/5.10.1)
* Updated [walautil](https://github.com/Purdue-PFL/walautil) for loop detection (forked from [cuplv/walautil](https://github.com/cuplv/walautil))
* Modified [Byteman](https://github.com/Purdue-PFL/byteman-patch) supporting throwing arbitrary exceptions at any program location with enhanced bytecode location search
* [CRIU Support](https://github.com/Purdue-PFL/jigawatts-criu) in Java (forked from [rh-jmc-team/jigawatts](https://github.com/rh-jmc-team/jigawatts))

## Citation

If you find this artifact to be useful for your research, please consider citing:

```
@inproceedings{qian2026csnake,
      author = {Qian, Shangshu and Tan, Lin and Zhang, Yongle},
      title = {CSnake: Detecting Self-Sustaining Cascading Failure via Causal Stitching of Fault Propagations},
      year = {2026},
      isbn = {9798400722127},
      publisher = {Association for Computing Machinery},
      address = {New York, NY, USA},
      url = {https://doi.org/10.1145/3767295.3769373},
      doi = {10.1145/3767295.3769373},
      booktitle = {Proceedings of the 21st European Conference on Computer Systems},
      pages = {1945–1963},
      numpages = {19},
      keywords = {distributed system, cascading failure, bug detection, fault injection, cloud computing},
      location = {McEwan Hall/The University of Edinburgh, Edinburgh, Scotland UK},
      series = {EUROSYS '26}
}
```
