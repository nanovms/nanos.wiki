# Linux Test Project
The [Linux Test Project](https://github.com/linux-test-project/ltp) testsuite contains a collection of tools for testing the Linux kernel and related features.

There are many tests for various syscalls that we can utilize for testing nanos.

# Configuring
```
$ git clone https://github.com/linux-test-project/ltp.git
$ cd ltp
$ make autotools
$ ./configure
```

# Shortcut to running a single test
If you need to execute a single test you actually does not need to compile whole LTP, if you want to run a syscall testcase following should work.
```
$ cd testcases/kernel/syscalls/foo
$ make
$ PATH=$PATH:$PWD ./foo01
```

More detailed instructions are at [LTP project page](https://github.com/linux-test-project/ltp)

# Running futex tests
LTP syscalls tests are executable binaries, so running them in Nanos is straightforward, like this:
```
cd testcases/kernel/syscalls/futex
ops run futex_wait01
```

# Current futex test results
Legend
* *TPASS* - test passed
* *TBROK* - test setup failed
* *TFAIL* - test failed

Testcase | Status | Failure reason / comments
---------|--------|---------
futex_wait01 | TFAIL | Incorrect syscall return - returned 110, expected -1 (error code should go into errno)
futex_wait02 | TBROK | shm_open(/LTP_futex_wait,O_RDWR\|O_CREAT\|O_EXCL,775): errno=ENOSYS(38): Function not implemented<br/>Uses fork - probably not needed for nanos; consider rewrite this test with pthreads
futex_wait03 | TPASS |
futex_wait04 | TPASS |
futex_wait05 | TBROK | mkdtemp(/tmp/vSudrh) failed: ENOENT
futex_wait_bitset01 | TBROK | mkdtemp(/tmp/QqqTem) failed: ENOENT
futex_wait_bitset02 | TBROK | mkdtemp(/tmp/8qVCqf) failed: ENOENT
futex_wake01 | TPASS |
futex_wake02 | TBROK | waitpid(2,0x10163fe64,0) failed: errno=ENOSYS(38): Function not implemented<br>Uses fork - probably not needed for nanos; consider rewrite this test with pthreads
futex_wake03 | TBROK | shm_open(/LTP_futex_wait,O_RDWR\|O_CREAT\|O_EXCL,775): errno=ENOSYS(38): Function not implemented<br/>Uses fork - probably not needed for nanos; consider rewrite this test with pthreads
futex_wake04 | TCONF | Test needs to be run as root (geteuid() == 0).<br/>Probably this test is not needed, as it tests some regression in linux kernel
