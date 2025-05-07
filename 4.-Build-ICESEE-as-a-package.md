To build and distribute ICESEE to PyPI (required for `pip install ICESEE`), ensure you have **setuptools**, **wheel**, and **twine** installed:

```bash
pip install setuptools wheel twine
```

1. Build the package:
```bash
python setup.py sdist bdist_wheel
```

2. Upload to PyPI (requires PyPI credentials):
```bash
twine upload dist/*
```

This makes ICESEE available for installation via `pip install ICESEE`.

---