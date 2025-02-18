Welcome to the TSM_CodingEnvironment wiki!

# Setting up your Mac for computational analysis
- Install homebrew
- Brew the latest version of python
```
brew install python-tk@3.12
```
- virtualenv -p python3 VirtualEnvironments/Python311
- activate virtualenv source mytest/bin/activate


Install Java:
- brew install openjdk
- echo 'export PATH="/opt/homebrew/opt/openjdk/bin:$PATH"' >> ~/.zshrc
- sudo ln -sfn /opt/homebrew/opt/openjdk/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk.jdk
- export CPPFLAGS="-I/opt/homebrew/opt/openjdk/include"

To allow yourself to create plots using Latex:
- brew install texlive


Python packages
1. Numpy
2. Scipy
3. Matplotlib
4. Wheel
5. Numba
6. Joblib
7. PyQt5 (deprecated)
8. PyQt6
9. glueviz
10. scanpy
11. decoupler

```
python -m pip install 'suite2p[gui]';
pip install --upgrade pip;
pip install git+https://github.com/saezlab/decoupler-py.git;
pip install git+https://github.com/saezlab/omnipath.git;
pip install numpy;
pip install numba;
pip install scipy;
pip install matplotlib;
pip install ipykernel;
pip install ipympl;
pip install dill;
pip install wheel;
pip install Cython;
pip install pysam;
pip install pandas;
pip install anndata;
pip install joblib;
pip install pyqt6;
pip install htseq;
pip install biomart;
pip install conorm;
pip install scanpy;
pip install harmonypy;
pip install FlowCal;
pip install mpl-scatter-density;
pip install leidenalg;
pip install pydeseq2;
```
```
pip install --upgrade pip;
pip install numpy;
pip install numba;
pip install scipy;
pip install matplotlib;
pip install ipykernel;
pip install ipympl;
pip install dill;
pip install wheel;
pip install Cython;
pip install pysam;
pip install pandas;
pip install anndata;
pip install joblib;
pip install pyqt6;
pip install mpl-scatter-density;
pip install conorm;
pip install pydeseq2;
pip install scanpy;
pip install htseq;
pip install biomart
pip install decoupler
```


**Python 3.10 venv**

```
pip install --upgrade pip;
python -m pip install 'suite2p[gui]';
pip install numpy;
pip install numba;
pip install scipy;
pip install matplotlib;
pip install ipykernel;
pip install ipywidgets;
pip install widgetsnbextension;
pip install ipympl;
pip install dill;
pip install wheel;
pip install Cython;
pip install pandas;
pip install anndata;
pip install joblib;
pip install pyqt6;
pip install mpl-scatter-density;
pip install fissa;
pip install tuncat;
pip install pybaselines;
pip install aicsimageio;
```


**Python 3.12 venv**
```
echo "What is the Python directory?"; read pythonDir;
echo "What is the Virtual Environment name?"; read venvName;

$pythonDir -m venv ~/VirtualEnvironments/$venvName;
```



```
pip install --upgrade pip;
pip install numba;
pip install -v "scipy==1.13.1";
#pip install -v "numpy==1.26.4";
pip install -v "numpy==1.22.4";
pip install matplotlib;
pip install ipykernel;
pip install ipympl;
pip install nbformat;
pip install dill;
pip install wheel;
pip install Cython;
pip install pysam;
pip install pandas;
pip install anndata;
pip install joblib;
pip install pyqt6;
pip install mpl-scatter-density;
pip install conorm;
pip install biomart;
pip install pydeseq2;
pip install htseq;
pip install scanpy;
pip install leidenalg;
pip install louvain;
pip install harmonypy;
pip install decoupler;
pip install omnipath;
pip install logger;
pip install cooler;
pip install setuptools;
```