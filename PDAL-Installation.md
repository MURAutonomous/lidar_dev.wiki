# PDAL_installation

The below instructions goes over how you can install PDAL on your device.

1. Install ninja
```
sudo apt-get install ninja-build
```

2. Download PDAL release version 2.1
```
https://github.com/PDAL/PDAL/releases/tag/2.1.0
```

3. Follow compilation steps in wiki
```
https://pdal.io/development/compilation/unix.html
```

4. Install pip for python/python3
```
sudo apt-get install python-pip
sudo apt-get install python3-pip
```

5. Install numpy, packaging, Cython

Python 2.7:
```
python -m pip install numpy packaging Cython
```

Python 3:
```
pip3 install numpy packaging Cython
```

6. Install PDAL for python

Python 2.7, numpy up to 1.16, needs custom compile flag so only PDAL 2.0.0:
```
python -m pip install PDAL=2.0.0
```

Python 3:
```
pip3 install PDAL
```

7. Test with `import pdal` in python, make sure `/usr/local/lib` is in your `LD_LIBRARY_PATH`