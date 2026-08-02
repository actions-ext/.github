# Extension Actions

Reusable GitHub Actions and GitHub Apps supporting [Python Project Templates](https://python-templates.dev/).

- [Actions website](https://actions.python-templates.dev/)
- [Python Project Templates on GitHub](https://github.com/python-project-templates)

> Extension Actions is not affiliated with GitHub.

## GitHub Apps

| App           | Source                                                                    | Service                                                                   | Description                                                                    |
| :------------ | :------------------------------------------------------------------------ | :------------------------------------------------------------------------ | :----------------------------------------------------------------------------- |
| Copier Update | [actions-ext/copier-update](https://github.com/actions-ext/copier-update) | [updates.python-templates.dev](https://updates.python-templates.dev/)     | Updates Copier-managed repositories and opens update pull requests.            |
| Automerge     | [actions-ext/automerge](https://github.com/actions-ext/automerge)         | [automerge.python-templates.dev](https://automerge.python-templates.dev/) | Merges labeled pull requests after checks finish and GitHub permits the merge. |

## GitHub Actions

### General

| Action                                                                                        | Reference                                  | Description                                                                |
| :-------------------------------------------------------------------------------------------- | :----------------------------------------- | :------------------------------------------------------------------------- |
| [Initialize variables](https://github.com/actions-ext/general/tree/main/initialize-variables) | `actions-ext/general/initialize-variables` | Initializes variables from push, pull request, and manual workflow events. |
| [Yardang Build](https://github.com/actions-ext/yardang)                                       | `actions-ext/yardang`                      | Installs Yardang, builds Sphinx documentation, and deploys GitHub Pages.   |

### Copier

| Action                                                                  | Reference                   | Description                                                           |
| :---------------------------------------------------------------------- | :-------------------------- | :-------------------------------------------------------------------- |
| [Copier Update](https://github.com/actions-ext/copier/tree/main/update) | `actions-ext/copier/update` | Updates a Copier-managed repository from its upstream template.       |
| [Copier Update (legacy)](https://github.com/actions-ext/copier-update)  | `actions-ext/copier-update` | Legacy compatibility action; replaced by `actions-ext/copier/update`. |

### C++

| Action                                                                              | Reference                           | Description                                                       |
| :---------------------------------------------------------------------------------- | :---------------------------------- | :---------------------------------------------------------------- |
| [Setup C++](https://github.com/actions-ext/cpp/tree/main/setup)                     | `actions-ext/cpp/setup`             | Configures the C++ toolchain, clang-format, and compiler caching. |
| [Setup vcpkg cache](https://github.com/actions-ext/cpp/tree/main/setup-vcpkg-cache) | `actions-ext/cpp/setup-vcpkg-cache` | Prepares a vcpkg checkout and caches binary packages.             |

### Node.js

| Action                                                            | Reference                | Description                                   |
| :---------------------------------------------------------------- | :----------------------- | :-------------------------------------------- |
| [Setup Node](https://github.com/actions-ext/node/tree/main/setup) | `actions-ext/node/setup` | Installs Node.js and configures pnpm caching. |

### Python

| Action                                                                                               | Reference                                     | Description                                                                         |
| :--------------------------------------------------------------------------------------------------- | :-------------------------------------------- | :---------------------------------------------------------------------------------- |
| [Setup Python](https://github.com/actions-ext/python/tree/main/setup)                                | `actions-ext/python/setup`                    | Installs Python and configures pip and uv caching.                                  |
| [Setup cibuildwheel](https://github.com/actions-ext/python/tree/main/setup-cibuildwheel)             | `actions-ext/python/setup-cibuildwheel`       | Installs cibuildwheel and configures caching.                                       |
| [Setup cibuildwheel cache](https://github.com/actions-ext/python/tree/main/setup-cibuildwheel-cache) | `actions-ext/python/setup-cibuildwheel-cache` | Configures cibuildwheel caching.                                                    |
| [Run cibuildwheel](https://github.com/actions-ext/python/tree/main/run-cibuildwheel)                 | `actions-ext/python/run-cibuildwheel`         | Builds Python wheels with cibuildwheel.                                             |
| [Upload distribution](https://github.com/actions-ext/python/tree/main/upload-dist)                   | `actions-ext/python/upload-dist`              | Uploads Python wheel or source-distribution artifacts.                              |
| [Download distribution](https://github.com/actions-ext/python/tree/main/download-dist)               | `actions-ext/python/download-dist`            | Downloads and installs Python wheel or source-distribution artifacts.               |
| [Test wheel](https://github.com/actions-ext/python/tree/main/test-wheel)                             | `actions-ext/python/test-wheel`               | Installs a wheel in a fresh environment and verifies a module import.               |
| [Test source distribution](https://github.com/actions-ext/python/tree/main/test-sdist)               | `actions-ext/python/test-sdist`               | Installs a source distribution in a fresh environment and verifies a module import. |

### Rust

| Action                                                            | Reference                | Description                                                      |
| :---------------------------------------------------------------- | :----------------------- | :--------------------------------------------------------------- |
| [Setup Rust](https://github.com/actions-ext/rust/tree/main/setup) | `actions-ext/rust/setup` | Installs the Rust compiler and utilities and configures caching. |
