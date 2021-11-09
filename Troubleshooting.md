# Startup Issues

`Error: map error` - this is typically caused by one of the following:

A kernel version that does not support the `BPF_MAP_CREATE` arguments convis uses.

Solution: run a more recent kernel, Linux 5.20+ is recommended.

A low memlock rlimit.

Solution: increase the limit with `ulimit -l`, `/etc/security/limits.conf`, or the Docker `--ulimit memlock` option if running in Docker.

These or other startup issues can be diagnosed by running `strace convis ...` and looking for the last system call that failed.
