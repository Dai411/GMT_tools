# Troubleshooting GMT Startup Failure in a Conda Environment: SQLite Shared-Library Symbol Mismatch

**Platform:** WSL2 / Ubuntu  
**Environment:** Conda 26.1.1 (`Carrara_310`- Python 3.10.15)  
**Affected software:** GMT 6.7.0, GDAL 3.13.3  
**Root cause identified:** An old SQLite shared library was being loaded by GDAL, and it did not export the symbol `sqlite3_error_offset`.

> **Status note:** The manual shared-library workaround was tested successfully. A Conda package-level repair was subsequently prepared with `--dry-run`, but the dry-run output alone does not prove that the package update has been applied. Complete the verification steps below after applying the transaction.

---

## Overview: Root Cause and Key Finding

This issue was caused by a runtime shared-library mismatch within the Conda environment, rather than a defect in GMT itself.

Although the environment contained `libsqlite 3.54.1`, the symbolic link `libsqlite3.so.0` still pointed to an older SQLite shared library (`libsqlite3.so.0.8.6`). This older library did not export the `sqlite3_error_offset` symbol required by GDAL 3.13.3.

An important lesson from this case is that **Conda's dependency solver checks declared package constraints, but does not guarantee that the selected runtime libraries provide all symbols required by compiled dependencies.** Consequently, an environment may appear dependency-consistent while still failing at runtime.

The issue was resolved immediately by correcting the SQLite shared-library symlink after verifying the SONAME and exported symbols. A Conda-managed package repair was then prepared to address the underlying package consistency.

**Key takeaway:** When encountering an `undefined symbol` error in a Conda-based scientific software environment, inspect the actual shared-library resolution, SONAME, and exported symbols before reinstalling the affected application or rebuilding the environment.

## 1. Symptom

Running GMT inside the activated Conda environment failed immediately:

```text
(Carrara_310) $ gmt
gmt: symbol lookup error: .../envs/Carrara_310/lib/libgdal.so.39:
undefined symbol: sqlite3_error_offset
```

This is a dynamic-linker symbol-resolution error. GMT loads GDAL-related libraries, and the loaded GDAL library requires the SQLite function `sqlite3_error_offset`. The SQLite shared library selected at runtime did not provide that symbol.

`sqlite3_error_offset()` was introduced in SQLite 3.38.0. Therefore, a sufficiently old SQLite runtime can cause this particular unresolved-symbol error when used with a library built against a newer SQLite API.

## 2. Initial diagnostics

Run these commands with the affected Conda environment activated:

```bash
which gmt
which gdal-config

echo "$LD_LIBRARY_PATH"

ldd "$CONDA_PREFIX/lib/libgdal.so.39" | grep -E 'sqlite|not found'

conda list | grep -E 'gmt|gdal|sqlite|libsqlite'
```

The investigation showed:

- GMT and `gdal-config` were both resolved inside `Carrara_310`.
- `LD_LIBRARY_PATH` was empty.
- GDAL resolved `libsqlite3.so.0` from the same Conda environment.
- The environment contained two SQLite-related Conda packages with different versions.

Relevant package records at the time of diagnosis:

```text
gdal       3.13.3
gmt        6.7.0
libsqlite  3.54.1
sqlite     3.32.3
```

The important distinction is that `sqlite` and `libsqlite` are separate Conda packages. Their presence in the same environment does not, by itself, prove which file the dynamic linker loads. Inspect the actual shared-library path and symbol table.

## 3. Identify the library selected at runtime

Inspect the SQLite library files and symbolic links:

```bash
ls -l "$CONDA_PREFIX/lib/libsqlite3.so"*
```

The affected environment showed:

```text
libsqlite3.so -> libsqlite3.so.0.8.6
libsqlite3.so.0 -> libsqlite3.so.0.8.6
libsqlite3.so.0.8.6        # old library
libsqlite3.so.3.54.1       # newer library
```

The exact file sizes and timestamps are machine-specific and are not important to the diagnosis.

Check whether the currently selected library exports the required symbol:

```bash
nm -D "$CONDA_PREFIX/lib/libsqlite3.so.0" \
  | grep sqlite3_error_offset
```

No output was returned. The SQLite command-line program also reported:

```text
3.32.3
```

This established that the environment's `libsqlite3.so.0` symlink selected the old library, which did not export `sqlite3_error_offset`.

## 4. Verify the newer library before changing the symlink

Do not assume that two files are interchangeable merely because their filenames look similar. Check their ELF SONAMEs and exported symbols:

```bash
readelf -d "$CONDA_PREFIX/lib/libsqlite3.so.0.8.6" | grep SONAME

readelf -d "$CONDA_PREFIX/lib/libsqlite3.so.3.54.1" | grep SONAME

nm -D "$CONDA_PREFIX/lib/libsqlite3.so.3.54.1" \
  | grep sqlite3_error_offset
```

In this case, both libraries reported the SONAME:

```text
libsqlite3.so.0
```

The newer library exported:

```text
sqlite3_error_offset
```

This provided evidence that the newer library could satisfy the missing-symbol requirement. Checking the SONAME was important before changing the link.

## 5. Successful immediate workaround: correct the symlink

**This workaround was tested successfully in the affected environment.**

First, back up the existing symlink:

```bash
cd "$CONDA_PREFIX/lib"

cp -a libsqlite3.so.0 libsqlite3.so.0.backup
```

Then point `libsqlite3.so.0` to the newer library:

```bash
ln -sfn libsqlite3.so.3.54.1 libsqlite3.so.0
```

Verify the target and symbol:

```bash
ls -l libsqlite3.so.0

nm -D libsqlite3.so.0 | grep sqlite3_error_offset
```

Then test GMT and GDAL:

```bash
gmt --version
gdalinfo --version
```

**Observed result:** GMT started successfully after the symlink was changed.

### Rollback

If the workaround causes a problem, restore the original symlink:

```bash
cd "$CONDA_PREFIX/lib"

rm libsqlite3.so.0
mv libsqlite3.so.0.backup libsqlite3.so.0
```

Do not delete the old library file itself as part of this rollback procedure.

### Important limitation

Manually changing a file managed by Conda is a workaround, not the preferred long-term package-management solution. A later package installation or update may replace the symlink. The package-level repair should therefore be completed and verified separately.

## 6. Prepare a Conda-managed repair

### Why a plain `conda install sqlite` may not fix the problem

Conda's dependency solver primarily evaluates package metadata and declared version constraints. It does not inspect whether an installed shared library actually exports every symbol required by another compiled library.

In this case, the environment contained `sqlite 3.32.3` and `libsqlite 3.54.1`. Although the installed package versions appeared to satisfy the declared dependency constraints, the runtime symlink `libsqlite3.so.0` still pointed to an old shared library (`libsqlite3.so.0.8.6`), which did not export `sqlite3_error_offset`.

Consequently, a generic installation request without an explicit version constraint might leave the existing package selection unchanged. The solver does not normally detect this kind of runtime symbol mismatch from dependency metadata alone.

To request a consistent, newer package selection, an explicit version constraint was used:

```bash
conda install -n Carrara_310 -c conda-forge \
  --dry-run --force-reinstall \
  sqlite=3.54.1 libsqlite=3.54.1
```

The dry-run proposed upgrading `sqlite` from 3.32.3 to 3.54.1, while retaining the existing `libsqlite 3.54.1` package. The proposed transaction therefore needed to be followed by direct verification of the shared-library symlink and exported symbols.

**Key lesson:** Conda dependency resolution verifies declared package constraints, not necessarily runtime ABI compatibility. For compiled geospatial software stacks, inspect the actual shared-library dependencies and exported symbols when diagnosing `undefined symbol` errors.

A dry-run transaction was tested:

```bash
conda install -n Carrara_310 -c conda-forge \
  --dry-run --force-reinstall \
  sqlite=3.54.1 libsqlite=3.54.1
```

The solver proposed:

```text
sqlite  3.32.3  ->  3.54.1
ncurses 6.5     ->  6.6
```

The displayed transaction did not propose changing GMT or GDAL. It showed approximately 1.1 MB of downloads.

The dry-run output is only a proposed transaction. It does not modify the environment and does not confirm that the package-level repair has been completed.

If the proposed transaction remains acceptable, apply it by removing `--dry-run`:

```bash
conda install -n Carrara_310 -c conda-forge \
  --force-reinstall \
  sqlite=3.54.1 libsqlite=3.54.1
```

After installation, inspect the actual files and links again. Do not assume the package transaction has corrected the link until the checks below pass.

## 7. Post-repair verification

With `Carrara_310` activated:

```bash
echo "===== SQLITE CLI ====="
sqlite3 --version

echo "===== SQLITE LIBRARIES ====="
ls -l "$CONDA_PREFIX/lib/libsqlite3.so"*

echo "===== REQUIRED SYMBOL ====="
nm -D "$CONDA_PREFIX/lib/libsqlite3.so.0" \
  | grep sqlite3_error_offset

echo "===== GDAL LINK ====="
ldd "$CONDA_PREFIX/lib/libgdal.so.39" \
  | grep -E 'sqlite|not found'

echo "===== GMT ====="
gmt --version

echo "===== GDAL ====="
gdalinfo --version
```

Expected checks:

1. The SQLite command-line tool reports the intended version.
2. `libsqlite3.so.0` resolves to a library that exports `sqlite3_error_offset`.
3. GDAL resolves SQLite from the intended Conda environment.
4. GMT and GDAL both start successfully.

If any check fails, stop before deleting the backup or making further manual changes. Inspect the new package file list and symlinks first.

## 8. Environment backup

Keep environment backups outside the environment directory. For example:

```bash
mkdir -p ~/conda_backups/Carrara_310

conda env export --from-history \
  > ~/conda_backups/Carrara_310/Carrara_310_history.yml

conda list --explicit \
  > ~/conda_backups/Carrara_310/Carrara_310_lock.txt
```

The files are written to the specified backup directory, regardless of the current working directory.

- `Carrara_310_history.yml` records the environment's explicitly requested Conda packages and is useful as a lightweight environment recipe.
- `Carrara_310_lock.txt` records explicit package URLs/builds for the current platform and is useful for reproducing the package set on a compatible platform.

These files serve different purposes; keep both.

## 9. Prevention and maintenance

### Prefer a consistent channel strategy

This environment contained packages from both `conda-forge` and `defaults`. Mixing channels can introduce dependency and ABI inconsistencies, particularly in compiled geospatial stacks.

For an environment intended to use conda-forge, consider enabling strict channel priority for that environment:

```bash
conda config --env --set channel_priority strict
```

This setting helps the solver prefer packages from higher-priority channels. It does not automatically migrate already-installed packages or guarantee that all future transactions are conflict-free.

Before a significant update, inspect the solver's proposed transaction:

```bash
conda install --dry-run ...
```

Avoid running broad updates such as `conda update --all` without reviewing the proposed changes.

### Avoid unnecessary manual edits to Conda-managed libraries

A manual symlink change can be useful for diagnosis or recovery, but package-managed files should ideally be restored to a consistent state through Conda. Keep a backup until the package-managed repair has been verified.

### Recheck the environment after updating compiled libraries

After updating SQLite, GDAL, PROJ, GMT, or other compiled geospatial packages, test the relevant command-line tools:

```bash
gmt --version
gdalinfo --version
```

For a deeper check, inspect the dynamic dependencies with `ldd`.

## 10. Key lesson

The error was not necessarily a defect in GMT itself. The decisive evidence came from tracing the dynamic dependency chain:

1. GMT failed while loading GDAL.
2. GDAL required `sqlite3_error_offset`.
3. The dynamic linker selected the environment's old `libsqlite3.so.0`.
4. That library did not export the required symbol.
5. A newer SQLite library in the same environment had the required symbol and the same SONAME.
6. Pointing the symlink to the newer library restored GMT startup.

**General troubleshooting principle:** When a Linux application reports `undefined symbol`, inspect the actual shared library selected at runtime, its exported symbols, and its SONAME before reinstalling the application or rebuilding the entire environment.

---

## Case status checklist

- [x] GMT startup failure reproduced.
- [x] GDAL-to-SQLite dependency identified.
- [x] Old SQLite library identified as the selected runtime library.
- [x] Newer library checked for SONAME and required symbol.
- [x] Symlink workaround applied and GMT startup restored.
- [ ] Conda package-level repair applied.
- [ ] Post-repair links and symbols verified.
- [ ] Environment backup files generated.

*Update this checklist after completing the Conda package-level repair.*
