# Vendor information for Sterling Orsten's `linalg` C++ header file

(https://github.com/sgorsten/linalg)

For more details about this file, see https://axd1967.github.io/vendor-branching/systems/TEMPLATE.html

---

To import `linalg` updates (= a "vendor drop"), please define these variables:

```
# vendor metadata

export V_VENDOR=sgorten		# there is an unintended typo here, sorry @sgorsten
export V_PROJECT=linalg
```

Define/update the vendor version `V_REF` to import when performing a drop:

```
export V_REF=v2.2

export V_VENDOR_REPO=$V_VENDOR/$V_PROJECT
export V_URL=https://github.com/$V_VENDOR_REPO.git
```


```
# local setup information

export V_VENDOR_DIR=vendor/$V_VENDOR/$V_PROJECT
export V_VENDOR_BRANCH=vendor/$V_VENDOR/$V_PROJECT/source 	# 'source' to distinguish from $V_VENDOR_BRANCH/contrib/* branches
export V_TAG=$V_VENDOR_DIR/$V_REF
export V_VENDOR_FILE=$V_VENDOR_DIR/VENDOR.md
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
