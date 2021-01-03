MacOS X Big Sur introduced some significant changes in how libraries are accessed which broke the ctypes module in Python, in turn impacting the VisPy and PyOpenGL packages. These issues should hopefully be fixed in future releases on Python, but in the meantime you can try the following to set up glue on MacOS X Big Sur:

```
conda create -n glue-bigsur -c conda-forge glueviz glue-wwt
conda activate glue-bigsur
conda remove --force vispy
pip install git+https://github.com/astrofrog/vispy@bigsur
conda remove --force pyopengl
pip install git+https://github.com/astrofrog/pyopengl@bigsur
```

This is a very hacky workaround, and should only be used if you absolutely cannot wait for a new release of Python which fixes these issues. What these lines do is install a modified version of VisPy and PyOpenGL which contain hard-coded paths to the OpenGL library.