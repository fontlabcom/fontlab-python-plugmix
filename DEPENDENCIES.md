<!-- this_file: DEPENDENCIES.md -->

# Dependencies

| Package                     | Use                                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `fontlab-fontlabapp>=1.2.44` | Required by the compatibility package and all bundles. Provides layer selection, writers, painters and owned menus. |
| `fontlab-fly>=1.3.0` | Supplies the `fly.ap.plugins` imports used by Extensions and Show Reporters. Required by the pack installer. |
| `fontlab-python-instamix>=1.0.21` | Bootstrapped by `install.vfpy` to install the Extensions and action script. |
| `fontlab-python-pens` | The offline runner installs an owned Pens checkout alongside App. |
| `hatchling` and `hatch-vcs` | Build package and derive version from git tags.                                                                                 |
| `pytest` and `pytest-cov`   | Offline tests and line and branch coverage reports. Test extra only.                                                                       |

FontLab 9 provides `fontlab` and MeVisLab `PythonQt` at runtime; neither is a
PyPI dependency.

## Independent documentation environment

Python 3.13 and uv 0.13.7 build the site separately from the product runtime.
The hash-locked `src_docs/requirements.txt` pins fly-january 0.4.0 with remote theme assets,
ProperDocs 1.6.7, MkDocs 1.6.1, MaterialX 10.1.8 and PyMdown Extensions
11.0.1. The theme provides the FontLab menu and footer.
