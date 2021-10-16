## Maintaining cura ports

Read [FreeBSD Porter's Handbook](https://docs.freebsd.org/en/books/porters-handbook/).

`cad/cura` depends on several packages maintained by third-parties and Ultimaker. Packages from Ultimaker are tagged with the version of `cad/cura`, and the versions must be identical, e.g. `4.11.0`. Note that Ultimaker did not tag some packages in the past intentionally or unintentionally. In that case, find out the tag used in the official build, and add it to `GH_TUPLE`.

Some packages from Ultimaker are forked from upstream. Such packages must be suffixed with a unique name to ensure it is a fork of the original.

* `devel/libnest2d-ultimaker`

Always use `poudriere` to test the ports.

## A typical workflow

FreeBSD bugzilla requires a patch when updating ports. For that purpose, use `ports` branch. This branch should be synced with the latest ports. After updating `ports` branch, commit the changes and push the branch.

Create a new branch from `ports`.

```console
git checkout ports
git checkout -b update_to_new_version
```

Modify `PORTVERSION`, and update all `distinfo`.

```console
for i in `realpath  */*`; do make -C $i makesum ; done
```

Modify the ports if necessary.

Merge the updated partial ports tree into the latest ports tree (use `ports-mgmt/portshaker`).

Run `poudriere bulk` with the merged ports tree. An example:

```console
poudriere bulk -j 14amd64 -z default -p default -C -t cad/cura
```

`-t` flag must be used to test the ports. the log must not include errors, and should not include warnings.

Install the new packages with `pkg(8)` from the package repository created by `poudriere bulk`.