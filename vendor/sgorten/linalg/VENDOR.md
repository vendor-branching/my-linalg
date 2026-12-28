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
export V_LOCAL_VENDOR_DIR=vendor/$V_VENDOR/$V_PROJECT
export V_VENDOR_BRANCH=vendor/$V_VENDOR/$V_PROJECT/source # to distinguish from $VENDOR/contrib branches
```

Define/update the vendor version `V_REF` to import when performing a drop:

```
export V_REF=v2.2
export V_TAG=$V_LOCAL_VENDOR_DIR/$V_REF
```

Then run these commands to perform the vendor drop:

```
git switch $V_VENDOR_BRANCH
git subtree pull --prefix=$V_LOCAL_VENDOR_DIR $V_URL $V_REF
git tag $V_TAG $V_VENDOR_BRANCH
git push --follow-tags $MY_REMOTE $V_TAG
git push $MY_REMOTE $V_VENDOR_BRANCH
```

And finally, merge (`--no-ff`) to `master` (or to an intermediate branch if you need to test the vendor drop)

```
git switch master
git merge --no-ff $V_TAG
```

Note that in later iterations, this file could become a script to further simplify things. Experience tells that writing such as script is not so trivial. 

