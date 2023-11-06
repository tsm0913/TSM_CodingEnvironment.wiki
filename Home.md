Welcome to the TSM_CodingEnvironment wiki!

- Install homebrew
- Brew the latest version of python
- Pip install virtualenv (pip3 install virtualenv)
- Create new virtualenv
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
pip install --upgrade pip;
pip3 install numpy;
pip3 install numba;
pip3 install scipy;
pip3 install matplotlib;
pip3 install ipykernel;
pip3 install ipympl;
pip3 install dill;
pip3 install wheel;
pip3 install Cython;
pip3 install pysam;
pip3 install pandas;
pip3 install anndata;
pip3 install joblib;
pip3 install pyqt6;
pip3 install htseq;
pip3 install biomart;
pip3 install conorm;
pip3 install scanpy;
pip3 install decoupler;
pip3 install FlowCal;
pip3 install mpl-scatter-density;
pip3 install leidenalg;
pip3 install pydeseq2;
```