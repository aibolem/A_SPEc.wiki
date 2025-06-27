# [Welcome to the rdkit wiki!](https://github.com/barionleg/rdkit/wiki/Home)

if some file missed ook here: https://registry.npmjs.org/rdkit/ to download .tgz file or at: https://registry.npmjs.org/rdkit/latest more about: https://stackoverflow.com/questions/15035786/download-source-from-npm-without-installing-it#:~:text=93-,Without%20npm,-%2C%20with%20the%20current

lets go:

https://barionleg.github.io/rdkit/Contrib/NIBRSubstructureFilters/FilterSet_NIBR2019_wPubChemExamples.html

![image](https://github.com/user-attachments/assets/6703d386-e07d-4777-9357-96216af65f2b)

... endless catalogue, linked and clear each compound finish here:

![image](https://github.com/user-attachments/assets/c3b41880-a5e3-4690-b57e-8b57f994e7b8)


https://barionleg.github.io/rdkit/Code/MinimalLib/demo/demo.html

![image](https://github.com/user-attachments/assets/befea577-5546-4d08-ab9e-72c77421fa92)
![image](https://github.com/user-attachments/assets/e4896fa4-d0c1-461e-a3d5-0f7aea238cdc)

https://barionleg.github.io/rdkit/Code/MinimalLib/demo/rgd_demo.html

RDKit-JS R Group Decomposition demo

https://barionleg.github.io/rdkit/Docs/Book/tosco_rgd.html

![image](https://github.com/user-attachments/assets/6135701c-c3bc-4692-a05e-ada06436d17c)
![image](https://github.com/user-attachments/assets/73faafc3-367a-48f4-af94-024577ac84b0)
![image](https://github.com/user-attachments/assets/89881736-a318-4168-addd-19cb6ef1b10b)
![image](https://github.com/user-attachments/assets/a45fcb67-75b2-4ba6-b993-17f8d308abf4)
...
![image](https://github.com/user-attachments/assets/8aae8267-c082-4f79-85c3-46ea33ef78a7)

https://barionleg.github.io/rdkit/Docs/Book/Overview.md

An overview of the RDKit

## What is it?

### Open source toolkit for cheminformatics
-   Business-friendly BSD license
-   Core data structures and algorithms in C++
-   Python 3.x wrappers generated using Boost.Python
-   Java and C\# wrappers generated with SWIG
-   JavaScript wrappers of most-important functionality
-   2D and 3D molecular operations 

... 

https://barionleg.github.io/rdkit/Docs/Book/Cartridge.md

# The RDKit database cartridge

## What is this?

This document is a tutorial and reference guide for the RDKit PostgreSQL cartridge.

...

https://barionleg.github.io/rdkit/Docs/Book/GettingStartedInC++.md

# Getting Started with the RDKit in C++

## What is this?

This document is intended to provide an overview of how one can use
the RDKit functionality from C++. Like the 'Getting Started with the
RDKit in Python' it is not comprehensive and it's not a manual.  It is
modelled very closely on the Python version, and most of the text will
be similar if not identical.  It is a work-in-progress, and will be
added to over the coming months.

...

https://barionleg.github.io/rdkit/Docs/Book/GettingStartedWithContributing.md

https://barionleg.github.io/rdkit/Docs/Book/Install.md

https://barionleg.github.io/rdkit/Docs/Book/

https://barionleg.github.io/rdkit/Docs/Book/


https://barionleg.github.io/rdkit/Contrib/pzc/p_con.html

![image](https://github.com/user-attachments/assets/a1a0fbeb-b652-4418-8f0e-f0aed8cac2e4)

https://barionleg.github.io/rdkit/Code/Demos/RDKit/Draw/draw.html

![image](https://github.com/user-attachments/assets/3a687339-8329-4deb-9cc2-798e7f413791)

https://barionleg.github.io/rdkit/Docs/Code/Chem/FragmentCatalogs.html

![image](https://github.com/user-attachments/assets/ef6fb534-d0e5-4276-a095-c8bfb57b8c15)

https://barionleg.github.io/rdkit/Code/Demos/RDKit/Basement/xpcom/test.html

![image](https://github.com/user-attachments/assets/867b21a2-caf0-4ce2-a58a-e382defe277a)

https://barionleg.github.io/rdkit/Code/Demos/RDKit/Basement/xpcom/demo/test.html

![image](https://github.com/user-attachments/assets/dada580a-522c-48a1-a70a-07cee5d17174)

https://barionleg.github.io/rdkit/Code/Demos/RDKit/Basement/xpcom/demo/test.mozrpc.html

![image](https://github.com/user-attachments/assets/ec631c26-cdca-437e-b526-d7171f3974ea)



___
___


# RDKit
[![Azure build Status](https://dev.azure.com/rdkit-builds/RDKit/_apis/build/status/rdkit.rdkit?branchName=master)](https://dev.azure.com/rdkit-builds/RDKit/_build/latest?definitionId=1&branchName=master)
[![DOI](https://zenodo.org/badge/10009991.svg)](https://zenodo.org/badge/latestdoi/10009991)


## What is it?

The [RDKit](https://www.rdkit.org) is a collection of cheminformatics and machine-learning software written in C++ and Python.

  * [BSD license](https://github.com/rdkit/rdkit/blob/master/license.txt) - a business friendly license for open source
  * Core data structures and algorithms in C++
  * [Python 3.x wrapper](https://www.rdkit.org/docs/GettingStartedInPython.html) generated using Boost.Python
  * Java and C# wrappers generated with SWIG
  * JavaScript (generated with emscripten) and CFFI wrappers around important functionality
  * 2D and 3D molecular operations
  * [Descriptor](https://www.rdkit.org/docs/GettingStartedInPython.html#list-of-available-descriptors) and [Fingerprint](http://www.rdkit.org/docs/GettingStartedInPython.html#list-of-available-fingerprints) generation for machine learning
  * Molecular database [cartridge](https://www.rdkit.org/docs/Cartridge.html) for PostgreSQL supporting substructure and similarity searches as well as many descriptor calculators
  * Cheminformatics nodes for [KNIME](https://www.knime.com/rdkit)
  * [Contrib](https://github.com/rdkit/rdkit/tree/master/Contrib) folder with useful community-contributed software harnessing the power of the RDKit


## Installation and getting started

If you are working in Python and using conda (our recommendation), installation is super easy:

```shell-session
$ conda install -c conda-forge rdkit
```

You can then take a look at our [Getting Started in Python](https://rdkit.org/docs/GettingStartedInPython.html) guide.

More detailed installation instructions are available in [Docs/Book/Install.md](https://github.com/rdkit/rdkit/blob/master/Docs/Book/Install.md).

## Documentation
Available on the [RDKit page](https://www.rdkit.org/docs/index.html)
and in the [Docs](https://github.com/rdkit/rdkit/tree/master/Docs) folder on GitHub

The [RDKit blog](https://greglandrum.github.io/rdkit-blog/) often has useful tips and tricks.

## Support and Community

If you have questions, comments, or suggestions, the best places for those are:

  * [GitHub discussions](https://github.com/rdkit/rdkit/discussions)
  * The [mailing list](https://sourceforge.net/p/rdkit/mailman/)

If you've found a bug or would like to request a feature, please [create an issue](https://github.com/rdkit/rdkit/issues)

We also have a [LinkedIn group](https://www.linkedin.com/groups/RDKit-8192558/about)

We have a yearly user group meeting (the UGM) where members of the community do presentations and lightning talks on things they've done with the RDKit. Materials from past UGMs, which can quite useful, are also online:
  * [2012 UGM, London](http://www.rdkit.org/UGM/2012/)
  * [2013 UGM, Hinxton](https://github.com/rdkit/UGM_2013)
  * [2014 UGM, Darmstadt](https://github.com/rdkit/UGM_2014)
  * [2015 UGM, Zurich](https://github.com/rdkit/UGM_2015)
  * [2016 UGM, Basel](https://github.com/rdkit/UGM_2016)
  * [2017 UGM, Berlin](https://github.com/rdkit/UGM_2017)
  * [2018 UGM, Cambridge](https://github.com/rdkit/UGM_2018)
  * [2019 UGM, Hamburg](https://github.com/rdkit/UGM_2019)
  * [2020 UGM, virtual](https://github.com/rdkit/UGM_2020)
  * [2021 UGM, virtual](https://github.com/rdkit/UGM_2021)
  * [2022 UGM, Berlin](https://github.com/rdkit/UGM_2022)
  * [2023 UGM, Mainz](https://github.com/rdkit/UGM_2023)
  * [2024 UGM, Zurich](https://github.com/rdkit/UGM_2024)

## License

Code released under the [BSD license](https://github.com/rdkit/rdkit/blob/master/license.txt).


https://greglandrum.github.io/rdkit-blog/posts/2023-01-18-fingerprint-generator-tutorial.html

![image](https://github.com/user-attachments/assets/73b726f5-ebb4-406b-8fd1-167116fc4d50)
