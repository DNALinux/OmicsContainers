# pyDOCK test data

These files are the receptor/ligand test pair from the upstream pyDOCK
repository at tag `v0.9.0`:

- `rec.pdb` — receptor PDB ([source](https://github.com/docking-org/pyDOCK/blob/v0.9.0/tests/rec.pdb))
- `xtal-lig.pdb` — co-crystallized ligand PDB ([source](https://github.com/docking-org/pyDOCK/blob/v0.9.0/tests/xtal-lig.pdb))

They are distributed under the upstream BSD-3-Clause license and are copied
into the image at `/usr/local/share/pyDOCK/testdata/`.

```bash
docker run -it --rm -v "$(pwd)":/home/dnalinux dnalinux/pydock:0.9.0-pip \
    pydock blastermaster run setup \
    --rec /usr/local/share/pyDOCK/testdata/rec.pdb \
    --lig /usr/local/share/pyDOCK/testdata/xtal-lig.pdb
```
