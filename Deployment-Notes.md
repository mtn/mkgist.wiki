Here's what needs to be done to deploy a version to pip:

```
python setup.py sdist bdist_wheel
twine upload dist/*
```

