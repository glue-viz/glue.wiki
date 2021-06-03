MacOS X Big Sur introduced some significant changes in how libraries are accessed which broke the ctypes module in Python, in turn impacting the VisPy and PyOpenGL packages. These issues should be fixed in future releases on Python, but in the meantime you can try the following to set up glue on MacOS X Big Sur:

```
conda create -n glue-bigsur -c glueviz glueviz=1.0 glue-wwt
conda activate glue-bigsur
conda remove --force vispy
pip install git+https://github.com/vispy/vispy
```

