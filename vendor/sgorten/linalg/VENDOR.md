# Vendor information for Sterling Orsten's linalg

(https://github.com/sgorsten/linalg)

To import updates whenever `linalg` changes, please start from these variables:

```
export V_VENDOR=sgorten
export V_REPO=linalg
export V_VENDOR_REPO=$V_VENDOR/$V_REPO
export V_URL=https://github.com/$V_VENDOR_REPO.git
export V_LOCAL_VENDOR_DIR=vendor/$V_VENDOR/$V_REPO
export V_VENDOR_BRANCH=vendor/$V_VENDOR/$V_REPO/source # to distinguish from $VENDOR/contrib branches
```

Define/update the vendor version to import when performing a drop:

```
export V_REF=v2.2
export V_TAG=$V_LOCAL_VENDOR_DIR/$V_REF
```

Then run these commands to perform the vendor drop:

```
git switch $V_VENDOR_BRANCH
git subtree pull --prefix=$V_LOCAL_VENDOR_DIR $V_URL $V_REF
git tag $V_TAG $V_VENDOR_BRANCH
git push --follow-tags $PROJECT_REMOTE $V_TAG
git push $PROJECT_REMOTE $V_VENDOR_BRANCH
```

And finally, merge (`--no-ff`) to `master` (or to an intermediate branch if you need to test the vendor drop)

```
git switch master
git merge --no-ff $V_TAG
```

