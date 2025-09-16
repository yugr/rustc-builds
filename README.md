To work around an error like this:
```
downloading https://ci-artifacts.rust-lang.org/rustc-builds/2848101ed585d93075013ab652ef82e1991b8a4d/rust-dev-nightly-x86_64-unknown-linux-gnu.tar.xz
curl: (22) The requested URL returned error: 404
Warning: Problem (retrying all errors). Will retry in 1 seconds. 3 retries
Warning: left.
curl: (22) The requested URL returned error: 404
Warning: Problem (retrying all errors). Will retry in 2 seconds. 2 retries
Warning: left.
curl: (22) The requested URL returned error: 404 #
Warning: Problem (retrying all errors). Will retry in 4 seconds. 1 retries
Warning: left.
curl: (22) The requested URL returned error: 404             #

ERROR: failed to download llvm from ci

    HELP: There could be two reasons behind this:
        1) The host triple is not supported for `download-ci-llvm`.
        2) Old builds get deleted after a certain time.
    HELP: In either case, disable `download-ci-llvm` in your bootstrap.toml:

    [llvm]
    download-ci-llvm = false
```
you can unpack archive from this repo to `build/x86_64-unknown-linux-gnu/ci-llvm`.
