_Note: If you have a question that doesn't show up below, please don't hesitate to drop a [https://github.com/nccgroup/PMapper/issues/new/choose](new issue)._ 

## Why does the `graph create` process take so long?

When you create a graph for an account, it may take a long time to process IAM or Lambda. The amount of time scales with the number of resources (IAM Users/Roles, Lambda functions, CloudFormation templates) in the account. 

## Where does PMapper store its data?

The CLI uses a per-OS root storage directory determined using `principalmapper/utils/storage.py`. It uses the value returned by Python's `sys.platform` to determine the location, with the following intended behavior:

* If the `PMAPPER_STORAGE` environment variable is set, then it is used to determine where data is stored.
* Otherwise, if `sys.platform` returns `win32` or `cygwin`, then `%APPDATA%\principalmapper` is the root storage location.
* Otherwise, if `sys.platform` returns `linux`, `freebsd`, or `openbsd*`, then it follows XDG conventions and checks for the `$XDG_DATA_HOME` environment variable. If that is not set, it defaults to `~/.local/share/principalmapper`.
* Otherwise, if `sys.platform` returns `darwin` (MacOS), then PMapper uses `~/Library/Application Support/com.nccgroup.principalmapper` as the storage root.