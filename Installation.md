On all operating systems installations of Python should include the pip tool. If not use your distributions package manager to install pip first. Then a simple call as follows should install all dependencies:

    pip install smallrnaseq

### Required dependencies

* numpy
* pandas
* matplotlib
* seaborn (requires scipy)
* biopython
* HTSeq

### Optional dependencies
* pycogent
* scikit-learn

_For python 3 installs_

You need to use the command pip3 instead if python 2 is also on your system, like in Ubuntu. When installing packages with apt you likely need to specify python 3. e.g. python3-numpy instead of python-numpy.

_For python 2.7 ONLY_

You will also need the future package. Run `pip install future` to install them. 

## Linux

### Ubuntu

### Fedora

You will likely need to run the following commands before everything works. These are mostly needed for HTSeq to install:

```
sudo dnf install zlib-devel bzip2-devel xz-devel samtools swig redhat-rpm-config python-devel
pip install cython pysam
```

## Windows

packages should install ok with the pip installer. In windows pip.exe is located under C:\Python34\Scripts. The future package is needed for python 2.7. If you have problems with matplotlib it is may be easier to install matplotlib in windows using the binary installer rather than using pip. You can download this [here](http://matplotlib.org/downloads.html). Pick the appropriate file for your python version  e.g. 'matplotlib-1.4.3.win32-py3.4.exe' for python 3.4.

Note that the Python pydata stack can also be installed at once using [miniconda](http://conda.pydata.org/miniconda.html). This includes a version of Python itself.

## Mac OSX (not tested yet)

Miniconda is recommended. To use it download and run the Mac OS X installer from http://conda.pydata.org/miniconda.html. The installer will automatically configure your system to use the Anaconda Python. You can then use pip to install the package as above.