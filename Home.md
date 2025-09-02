# Installation

It is not necessary to run `setup.py build_ext --inplace` or `py -m build` then install from dist, because the package has long been configured for self-assembly.  More clear way to build and install `exts` (cython extensions) from repo root:

    cd  ./py_ballisticcalc.exts
    pip install -e .

To remove just `pip uninstall py_ballisticcalc.exts`

This is because when installing through pip it tries to build wheel using `setup.py` or `pyproject.toml`, which creates an isolated environment, downloads build dependencies (like setuptools and cython) and then builds wheel, then installs package using this wheel.  So if using -e flag it installs it locally in editable mode (not to the site packages).  Then if you change the code in pyx/pxd you can re-run `pip install -e .` to recompile binaries.  With pure python modules you should not rerun pip install after changes, except in cases when you added entries to pyproject.toml, setup.py, etc.

Or to ensure all dependencies, from repo-root:
```
pip install -e .[dev,charts]
pip install -e ./py_ballisticcalc.exts[dev]
```

Alternative:
```
cd ./py_ballisticcalc.exts
pip install cython
python setup.py build_ext --inplace
```

Now with `uv`:

* `uv pip install -e py_ballisticcalc_exts --no-cache`
* `uv sync --dev` alone will removes exts
* `python .\py_ballisticcalc.exts\scripts\cleanup.py` should removes old build artifacts
* `uv sync --dev --extra exts --no-cache` should force rebuild


# Development
`uv sync --python="3.12" --dev --extra exts`

(Without the `--python` argument it will default to the earliest supported version of Python.)

Then to get into the virtual environment that creates run: `.venv\Scripts\activate`

## Test

* `pytest tests` ... add ` -o log_cli=true -o log_cli_level=WARNING` to display logger statements even on success.
* `pytest tests --engine="scipy_engine"`
* `pytest tests/zero_finding.py --engine="cythonized_euler_engine"`

There are also Cython-specific tests in the Cython project subfolder: `pytest .\py_ballisticcalc.exts\tests --engine"cythonized_rk4_engine"`

[This Powershell script](https://gist.github.com/dbookstaber/0a612a900928a91840c1f7668873d7c5) tests all engines and produces a summary.


### Coverage

* `pytest --cov=py_ballisticcalc --cov-report=term-missing` lists coverage% and lines missing coverage by module.
* `pytest --cov=py_ballisticcalc --cov-report=html` generates HTML report in `htmlcov` subfolders

We can also include cython coverage.
```shell
python scripts\sync_cython_sources.py
pytest --engine="cythonized_rk4_engine" --cov=py_ballisticcalc --cov=py_ballisticcalc_exts --cov-report=html
```

## Other checks

1. `mypy`
2. `uv run ruff check`
3. **Docstrings:** `pydocstyle .\py_ballisticcalc\`
4. **Doctests:** `.\scripts\run_doctest.py`
5. `uv run ruff format --diff` to check Black-style formatting.

# Documentation
Code should use [Google style DocStrings](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html).

[Good example of documentation style we want for this project](https://docs.pydantic.dev/latest).

## [MkDocs](https://www.mkdocs.org/getting-started/#adding-pages)
Use pure package installed only, because `mkdocs` can't read docstrings from `.pyx` and `.pyd`.  To prepare venv for mkdocs use `pip install -e .[docs]`.

Then start server by running `mkdocs serve`.  Modify `mkdocs.yml` and `docs/**/*.md` on the fly to see changes.

Helpful references:

* https://squidfunk.github.io/mkdocs-material/reference/

# Usage Notes

## Coordinates

* x: distance (downrange): Positive is the direction projectile leaves muzzle
* y: vertical (drop): Positive is up
* z: windage (horizontal): Positive is towards right

For Wind (ref `conditions.py::Wind`):
* direction_from = 0 degrees (12 O'Clock) is blowing from behind shooter.
* direction_from = 90 degrees (3 O'Clock) is blowing from shooter's left towards right.

# Atmospheric calculations
From the [U.S. Standard Atmosphere, 1976](https://www.ngdc.noaa.gov/stp/space-weather/online-publications/miscellaneous/us-standard-atmosphere-1976/us-standard-atmosphere_st76-1562_noaa.pdf) model, from sea level to 11km altitude:

* H = altitude
* $g_0 = 9.80665 \text{ m/s²}$  (Gravitational constant at sea level)
* $T_0 = 288.15 \text{ K}$  (Standard temperature at sea level)
* $M_0 = 28.9644 \text{ kg/kmol}$  (Mass of dry air)
* $L_m = -6.5 \text{ K/km}$  (Temperature Lapse Rate)
* $R^* = 8.31432 \times 10^{-3} \text{ N·m/(kmol·K)}$  (Gas constant)

Standard temperature at altitude $T_m(H) = T_0 + L_m \cdot H$

Standard pressure at altitude $P(H) = P_b \left( 1+ \frac{H \cdot L_m}{T_m} \right)^{\frac{-g_0 \cdot M_0}{R^* \cdot L_m}} $

