# postgres-connector-c
A lightweight CMake-based wrapper for the PostgreSQL libpq client library. It provides a minimal build environment—similar to `mariadb-connector-c` allowing you to compile libpq independently for client applications without the overhead of the full PostgreSQL suite.

## Updating PostgreSQL
1. In `CMakeLists.txt`, change `VERSION` in `project()` and the `URL_HASH` of the tarball.
2. Compare the feature flags (`HAVE_...`) in `CMakeLists.txt` with `src/include/pg_config.h.in` and `meson.build` of the new version. PostgreSQL's own build detects them, this wrapper sets them by hand. A missing flag does not break the build, but libpq silently uses a fallback or leaves out a feature.
