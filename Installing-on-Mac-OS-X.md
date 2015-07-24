After you have followed steps to install the [OpenQuake Risklib](https://github.com/gem/oq-risklib/wiki/Installing-on-Mac) you need some more dependencies to run the RMTK:

```bash
$ sudo port install py27-matplotlib py27-matplotlib-basemap py27-ipython
$ sudo sudo port select --set ipython ipython27
```

The RMTK must be in the `PYTHONPATH`.