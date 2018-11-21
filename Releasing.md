## PYPI

```
python setup.py sdist
twine upload dist/pccora-??.tar.gz
```

## Anaconda

Example `.condarc`:

```
# file ~/.condarc
channels:
  - conda-forge
  - defaults
  - travis
  - kinow
anaconda_upload: false
```

If necessary to upload a new version of `construct`:

```
conda skeleton pypi construct
anaconda upload /home/kinow/Development/python/anaconda3/conda-bld/linux-64/construct-2.5.1-py37_0.tar.bz2
```

Then just need to build and upload it.

```
conda build .
anaconda upload /home/kinow/Development/python/anaconda3/conda-bld/linux-64/pccora-????
```