# Vendor information for Sterling Orsten's `linalg` C++ header file

(https://github.com/sgorsten/linalg)

Why this VENDOR.md file?

Everything that is imported from outside of a project should somehow be documented so that the original artefacts can always be retrieved and their copies in your project can be updated. While this cannot be done by simply "stuffing" a copy somewhere, this is a frequent way of working in many projects that will lead to issues later.

This file is located in the master branch, not in the vendor branch.

---

To import `linalg` updates (= a "vendor drop"), please define these variables:

```
export V_VENDOR=sgorten		# there is an unintended typo here, sorry @sgorsten
export V_PROJECT=linalg

export V_VENDOR_REPO=$V_VENDOR/$V_PROJECT
export V_URL=https://github.com/$V_VENDOR_REPO.git

export V_VENDOR_DIR=vendor/$V_VENDOR/$V_PROJECT
export V_VENDOR_BRANCH=vendor/$V_VENDOR/$V_PROJECT/source 	# 'source' to distinguish from $V_VENDOR_BRANCH/contrib/* branches
export V_VENDOR_FILE=$V_VENDOR_DIR/VENDOR.md
```

Define/update the vendor version `V_REF` to import when performing a drop:

```
export V_REF=v2.2
export V_TAG=$V_VENDOR_DIR/$V_REF
```

Then run following commands to perform the vendor drop:

```
git switch master		# never touch anything in the vendor branch ($V_VENDOR_BRANCH)!
nano $V_VENDOR_FILE		# here, update V_REF to define which version must be imported
git commit

git switch $V_VENDOR_BRANCH
git subtree pull --prefix=$V_VENDOR_DIR $V_URL $V_REF
git tag $V_TAG
git push --tags $V_VENDOR_BRANCH

git switch master
git merge --no-ff $V_TAG
```

## Other information that might be needed in the vendor file

Note that in later iterations, this file could become a script to further simplify things. Experience tells that writing such as script is not so trivial. 

Why naming `V_*`? So you can run `env | grep V_`.
