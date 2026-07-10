# AGENTS.md

## Cursor Cloud specific instructions

Folium is a pure Python library (published as `folium`) that generates interactive
Leaflet.js maps as standalone HTML. There is **no server, backend, database, or
long-running service** — "running the app" means importing `folium` and rendering
a map to HTML.

### Environment
- Uses the system Python 3.12. Packages are installed with
  `pip install --break-system-packages` (Ubuntu's Python is PEP 668 externally
  managed, and no `python3-venv` is required this way). The startup update script
  already runs the editable install + `requirements-dev.txt`, so dependencies
  (including the geospatial stack: `geopandas`, `cartopy`, `shapely`, `pyproj`)
  are available.
- `setuptools_scm` derives the version from git tags. Editable install still works
  without tags; run `git fetch origin --tags` if you need an accurate version.

### Run / build / lint / test
- Run (smoke test the library):
  `python3 -c "import folium; m=folium.Map(location=[0,0]); m.save('/tmp/m.html')"`
- Build the distribution: `python3 -m build`
- Lint: `python3 -m flake8 folium` (the repo's flake8 config lives under the
  `[tool:pytest]` section of `setup.cfg` for the `pytest-flake8` plugin, so a plain
  `flake8` run uses defaults; the CI also lints notebooks with `flake8-nb`).
- Test: `python3 -m pytest --ignore=tests/selenium -p no:flake8`

### Known gotchas
- **`pytest-flake8` is incompatible with pytest 9** (uses an old
  `pytest_collect_file` hook signature) and breaks collection entirely. Always pass
  `-p no:flake8` to pytest; run style checks via `flake8` directly instead.
- A few unit tests fail against the newer (unpinned) dependency versions installed
  here, not because of a code regression: `test_figure_html` (branca now wraps
  output in `<html>` tags), `TestFolium::test_init` (pytest 8+ dropped nose-style
  `setup()` methods), and `test_icon_valid_marker_colors` (`pytest.warns(None)` was
  removed in pytest 8). The other ~144 tests pass.
- The `tests/selenium/` suite needs Chrome + chromedriver and is excluded by default.
