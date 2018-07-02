**This is a DRAFT version**

# Installation
1. Install [SageMath](https://doc.sagemath.org/html/en/installation/)
2. Install python modules
    - Line profiler: `sudo -H sage -pip install "line_profiler"`
    - igraph: `sudo -H sage -pip install python-igraph`
2. Compile [CoxIter](https://rgugliel.github.io/CoxIter) into a binary `./CoxIter/coxiter`.

# Usage
There are several ways to start this module:
1. From command line: `sage vinberg-algorithm.sage`
2. By import: in your sagemath notebook `import vinberg-algorithm`
3. From `sage` interactive environment:
   1. attach the module: `attach('vinberg-algorithm.sage')`
   2. Create the algorithm instance from a square integer matrix M: `a = VinAl(M)`
   3. Find roots: `a.FindRoots()`
