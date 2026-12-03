---
layout: post
title: Highlighting rust errors in compilation-mode
description: Another emacs patch
---

The purpose of this article is to explain the steps to submit a patch to emacs.

## Background: previous emacs patch, compilation-mode highlighting g++ errors in Python package build

In March 2026, [I wrote about an issue in emacs compilation-mode](https://tdhock.github.io/blog/2026/emacs-compile/).
Usually, compilation-mode highlights compiler error messages, so that you can click on the error message to move to the line in the file which caused the error.
I was preparing a class about calling C++ functions from R and Python, and I noticed that on Ubuntu, using g++ to compile C++ code in a python package, there were errors that failed to highlight as expected in compilation-mode.
So I first found a work-around, to get it to work in my emacs.
Then I wrote a patch, so that the fix would be available by default in future emacs releases.
The patch was accepted, and available starting in Emacs 31.1 (Aug 2026).

## compilation-mode with rust only works

In Nov 2026, a PHD student suggested using Rust, so I wrote [an investigation about the feasibility using current tools](https://tdhock.github.io/blog/2026/rust-pkg/).
One product of that exploration is [the `isoreg_dp_rust` repo](https://github.com/tdhock/isoreg_dp_rust), which contains a Rust command line interface to call my dynamic programming algorithm for isotonic regression.
In that pure-Rust project, highlighting works in compilation-mode, as shown below.

![error hilite ok rust only](/assets/img/2026-12-03-emacs-rust/isoreg_dp_rust_error_hilite_ok.png)

## Issue: compilation-mode rustc errors not highlighted in Python package build

The [`isoreg_dp_pyo3` repo](https://github.com/tdhock/isoreg_dp_pyo3) has the same Rust function `isoreg_dp()`, but Emacs does not correctly highlight rustc errors, as shown below.

![no hilite from python package build](/assets/img/2026-12-03-emacs-rust/isoreg_dp_rust_error_python_no_hilite.png)

The issue is the same as in my previous patch: the python build adds leading spaces to each line of the rustc output.
Emacs highlights the rustc error with leading spaces, but incorrectly: the right arrow is included in the file name, so the link is broken (there is no file named `--> src/lib.rs` but there is a file `src/lib.rs`).

## running emacs tests

First thing to do, before modify any emacs source code, is to run their tests on my machine.

```
cd ~/emacs
git pull

(base) hoct2726@dinf-thock-02i:~/emacs[master]$ ./configure --with-gif=ifavailable --with-gnutls=yes
checking for xcrun... no
…
checking for gcc_jit_context_acquire in -lgccjit... no
configure: WARNING: Elisp native compiler can't be enabled as libgccjit was not
found.
Please try installing libgccjit or a similar package if you want to have it
enabled.
checking for libgccjit.h... no
configure: WARNING: Elisp native compiler can't be enabled as libgccjit header files
were not found.
Please try installing libgccjit-dev or a similar package if you want to have it
enabled.
checking for libpng >= 1.0.0... yes
checking whether png_longjmp is declared... yes
checking for tiffio.h... yes
checking for TIFFGetVersion in -ltiff... yes
checking for gif_lib.h... no
configure: error: The following required libraries were not found:
     gnutls
Maybe some development libraries/packages are missing?
To build anyway, give:
     --with-gnutls=ifavailable
as options to configure.
```

Above indicates that gnutls is missing (this explains why package-install has not been working in this version of emacs), fix is:

```
(base) hoct2726@dinf-thock-02i:~/emacs[master]$ sudo apt install gnutls-dev
[sudo] password for hoct2726: 
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
Note, selecting 'libgnutls28-dev' instead of 'gnutls-dev'
The following additional packages will be installed:
  libgmp-dev libgmpxx4ldbl libgnutls-dane0t64 libgnutls-openssl27t64 libidn2-dev
  libp11-kit-dev libtasn1-6-dev libtasn1-doc libunbound8 nettle-dev
Suggested packages:
  gmp-doc libgmp10-doc libmpfr-dev gnutls-bin gnutls-doc p11-kit-doc
The following NEW packages will be installed:
  libgmp-dev libgmpxx4ldbl libgnutls-dane0t64 libgnutls-openssl27t64 libgnutls28-dev
  libidn2-dev libp11-kit-dev libtasn1-6-dev libtasn1-doc libunbound8 nettle-dev
…

(base) hoct2726@dinf-thock-02i:~/emacs[master]$ ./configure --with-gif=ifavailable --with-gnutls=yes
checking for xcrun... no
…
config.status: executing etc-refcards-emacsver.tex commands

make
…
/usr/bin/ld: /home/local/USHERBROOKE/hoct2726/emacs/src/bignum.h:79:(.text+0x2fbd): undefined reference to `mpz_set_si'
collect2: error: ld returned 1 exit status
make[2]: *** [Makefile:705: temacs] Error 1
make[2]: Leaving directory '/home/local/USHERBROOKE/hoct2726/emacs/src'
make[1]: *** [Makefile:549: src] Error 2
make[1]: Leaving directory '/home/local/USHERBROOKE/hoct2726/emacs'
make[1]: Entering directory '/home/local/USHERBROOKE/hoct2726/emacs'
***
*** "make all" failed with exit status 2.
***
*** You could try to:
*** - run "make bootstrap", which might fix the problem
*** - run "make V=1", which displays the full commands invoked by make,
***   to further investigate the problem
***
make[1]: *** [Makefile:413: advice-on-failure] Error 2
make[1]: Leaving directory '/home/local/USHERBROOKE/hoct2726/emacs'
make: *** [Makefile:369: all] Error 2

(base) hoct2726@dinf-thock-02i:~/emacs[master]$ make bootstrap
make actual-bootstrap || make advice-on-failure make-target=bootstrap exit-status=$?
…
make sanity-check make-target=bootstrap
make[1]: Entering directory '/home/local/USHERBROOKE/hoct2726/emacs'
make[1]: Leaving directory '/home/local/USHERBROOKE/hoct2726/emacs'


(base) hoct2726@dinf-thock-02i:~/emacs[master]$ rm -f lisp/progmodes/compile.elc && src/emacs -batch -Q -l test/lisp/progmodes/compile-tests.el -l ert -f ert-run-tests-batch-and-exit
Running 3 tests (2026-12-03 11:29:55-0500, selector ‘t’)
   passed  1/3  compile-test-error-regexps (0.055662 sec)
   passed  2/3  compile-test-functions (0.000106 sec)
   passed  3/3  compile-test-grep-regexps (0.001249 sec)

Ran 3 tests, 3 results as expected, 0 unexpected (2026-12-03 11:29:56-0500, 0.057153 sec)

(base) hoct2726@dinf-thock-02i:~/emacs[master]$ src/emacs --version
GNU Emacs 32.0.50
Development version 23dceb61f3df on master branch; build date 2026-12-03.
Copyright (C) 2026 Free Software Foundation, Inc.
GNU Emacs comes with ABSOLUTELY NO WARRANTY.
You may redistribute copies of GNU Emacs
under the terms of the GNU General Public License.
For more information about these matters, see the file named COPYING.
```

The output above indicates I have built the dev version of emacs, and all the compile tests pass.

## add test case

The incorrectly highlighted lines are (python, R)

```
  error: expected expression, found `}`
    --> src/lib.rs:24:3

   error[E0308]: arguments to this function are incorrect
     --> src/lib.rs:33:3
```

The new test cases added to `test/lisp/progmodes/compile-tests.el` section rust:

```elisp
    (rust
     "  error: expected expression, found `}`\n    --> src/lib.rs:24:3"
     1 3 24 "src/lib.rs" error)
    (rust
     "   error[E0308]: arguments to this function are incorrect\n     --> src/lib.rs:33:3"
     1 3 33 "src/lib.rs" error)
```

Re-running tests gives failure, as expected:

```
(base) hoct2726@dinf-thock-02i:~/emacs[master]$ rm -f lisp/progmodes/compile.elc && src/emacs -batch -Q -l test/lisp/progmodes/compile-tests.el -l ert -f ert-run-tests-batch-and-exit
Running 3 tests (2026-12-03 11:36:26-0500, selector ‘t’)
Test compile-test-error-regexps backtrace:
  signal(ert-test-failed (((should msg) :form msg :value nil)))
  …
  normal-top-level()
Test compile-test-error-regexps condition:
    testcase: (rust "  error: expected expression, found `}`
                  --> src/lib.rs:24:3" 1 3 24 "src/lib.rs" error)
    (ert-test-failed ((should msg) :form msg :value nil))
   FAILED  1/3  compile-test-error-regexps (0.049838 sec) at test/lisp/progmodes/compile-tests.el:563
   passed  2/3  compile-test-functions (0.000270 sec)
   passed  3/3  compile-test-grep-regexps (0.001950 sec)

Ran 3 tests, 2 results as expected, 1 unexpected (2026-12-03 12:02:16-0500, 0.138059 sec)

1 unexpected results:
   FAILED  compile-test-error-regexps
```

## modify parsing code

Now we modify the rust regex in `lisp/progmodes/compile.el` variable `compilation-error-regexp-alist-alist` to be:

```elisp
    (rust
     ,(rx bol
          (* " ") ; leading spaces output in R/Python package builds.
          (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
          (? "[" (+ (in "A-Z" "0-9")) "]") ":" (* nonl)
          "\n" (+ " ") "-->"
          " " (group-n 4 (+ nonl))        ; file
          ":" (group-n 5 (+ (in "0-9")))  ; line
          ":" (group-n 6 (+ (in "0-9")))) ; column
     4 5 6 (2 . 3)
     nil
     (1 compilation-error-face)
     (2 compilation-warning-face)
     (3 compilation-info-face))
```

The diff is:

```
-     ,(rx bol (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
+     ,(rx bol
+          (* " ") ; leading spaces output in R/Python package builds.
+          (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
```

## Re-run tests

The output above indicates an un-expected number of tests, because I added two:

```
(base) hoct2726@dinf-thock-02i:~/emacs[master*]$ rm -f lisp/progmodes/compile.elc && src/emacs -batch -Q -l test/lisp/progmodes/compile-tests.el -l ert -f ert-run-tests-batch-and-exit
Running 3 tests (2026-12-03 12:01:06-0500, selector ‘t’)
Test compile-test-error-regexps backtrace:
  signal(ert-test-failed (((should (eq compilation-num-errors-found 11
…
normal-top-level()
Test compile-test-error-regexps condition:
    (ert-test-failed
     ((should (eq compilation-num-errors-found 113)) :form (eq 115 113)
      :value nil))
   FAILED  1/3  compile-test-error-regexps (0.056042 sec) at test/lisp/progmodes/compile-tests.el:563
   passed  2/3  compile-test-functions (0.000314 sec)
   passed  3/3  compile-test-grep-regexps (0.001919 sec)

Ran 3 tests, 2 results as expected, 1 unexpected (2026-12-03 12:01:06-0500, 0.135633 sec)

1 unexpected results:
   FAILED  compile-test-error-regexps
```

Then changing `compilation-num-errors-found 115` the tests pass:

```
(base) hoct2726@dinf-thock-02i:~/emacs[master*]$ rm -f lisp/progmodes/compile.elc && src/emacs -batch -Q -l test/lisp/progmodes/compile-tests.el -l ert -f ert-run-tests-batch-and-exit
Running 3 tests (2026-12-03 12:03:36-0500, selector ‘t’)
   passed  1/3  compile-test-error-regexps (0.055479 sec)
   passed  2/3  compile-test-functions (0.000105 sec)
   passed  3/3  compile-test-grep-regexps (0.001220 sec)

Ran 3 tests, 3 results as expected, 0 unexpected (2026-12-03 12:03:36-0500, 0.056944 sec)
```

## verify in compilation.txt

I added new examples in `etc/compilation.txt`, and viewed it in several versions of emacs:

![viewing compilation.txt in old and new versions of emacs](/assets/img/2026-12-03-emacs-rust/compilation-emacs-old-new.png)

* left: old emacs, unmodified.
* right top: new emacs, unmodified. We see there is a change in how the third rust example is parsed (red versus black text for the word "error" and both lines now link, instead of just the file name).
* right bottom: new emacs, with modified rust regex. We see that the new errors with leading spaces have underlines, indicating correct highlighting.

## diff

```
(base) hoct2726@dinf-thock-02i:~/emacs[master*]$ git diff
diff --git a/lisp/progmodes/compile.el b/lisp/progmodes/compile.el
index 14db65285ae..523400f13ac 100644
--- a/lisp/progmodes/compile.el
+++ b/lisp/progmodes/compile.el
@@ -436,7 +436,9 @@ compilation-error-regexp-alist-alist
 
     ;; This must precede the `gnu' rule or the latter would match instead.
     (rust
-     ,(rx bol (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
+     ,(rx bol
+          (* " ") ; leading spaces output in R/Python package builds.
+          (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
           (? "[" (+ (in "A-Z" "0-9")) "]") ":" (* nonl)
           "\n" (+ " ") "-->"
           " " (group-n 4 (+ nonl))        ; file
diff --git a/test/lisp/progmodes/compile-tests.el b/test/lisp/progmodes/compile-tests.el
index 7ccb204dae1..0d899bf3210 100644
--- a/test/lisp/progmodes/compile-tests.el
+++ b/test/lisp/progmodes/compile-tests.el
@@ -397,6 +397,12 @@ compile-tests--test-regexps-data
      "unused-variable: Local variable `var` is assigned to but never used\n --> src/lib.py:7:5"
(base) hoct2726@dinf-thock-02i:~/emacs[master*]$ git diff
diff --git a/etc/compilation.txt b/etc/compilation.txt
index 4ac776b3ffc..361958400ec 100644
--- a/etc/compilation.txt
+++ b/etc/compilation.txt
@@ -766,6 +766,10 @@ unused-variable: Local variable `var` is assigned to but never used
 
 symbols: rust rust-panic
 
+  error: expected expression, found `}`
+    --> src/lib.rs:24:3
+   error[E0308]: arguments to this function are incorrect
+     --> src/lib.rs:33:3
 error[E0277]: `Foo` is not an iterator
   --> src/main.rs:4:16
 warning: borrow of packed field is unsafe and requires unsafe function or block (error E0133)
diff --git a/lisp/progmodes/compile.el b/lisp/progmodes/compile.el
index 14db65285ae..523400f13ac 100644
--- a/lisp/progmodes/compile.el
+++ b/lisp/progmodes/compile.el
@@ -436,7 +436,9 @@ compilation-error-regexp-alist-alist
 
     ;; This must precede the `gnu' rule or the latter would match instead.
     (rust
-     ,(rx bol (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
+     ,(rx bol
+          (* " ") ; leading spaces output in R/Python package builds.
+          (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
           (? "[" (+ (in "A-Z" "0-9")) "]") ":" (* nonl)
           "\n" (+ " ") "-->"
           " " (group-n 4 (+ nonl))        ; file
diff --git a/test/lisp/progmodes/compile-tests.el b/test/lisp/progmodes/compile-tests.el
index 7ccb204dae1..33dcd313175 100644
--- a/test/lisp/progmodes/compile-tests.el
+++ b/test/lisp/progmodes/compile-tests.el
@@ -397,6 +397,12 @@ compile-tests--test-regexps-data
      "unused-variable: Local variable `var` is assigned to but never used\n --> src/lib.py:7:5"
      1 5 7 "src/lib.py" error)
     ;; rust
+    (rust
+     "  error: expected expression, found `}`\n    --> src/lib.rs:24:3"
+     1 3 24 "src/lib.rs" error)
+    (rust
+     "   error[E0308]: arguments to this function are incorrect\n     --> src/lib.rs:33:3"
+     1 3 33 "src/lib.rs" error)
     (rust
      "error[E0277]: `Foo` is not an iterator\n --> src/main.rs:4:16"
      1 16 4 "src/main.rs" error)
@@ -577,7 +583,7 @@ compile-test-error-regexps
                    1 15 5 "alpha.c")))
         (compile--test-error-line test))
 
-      (should (eq compilation-num-errors-found 113))
+      (should (eq compilation-num-errors-found 115))
       (should (eq compilation-num-warnings-found 37))
       (should (eq compilation-num-infos-found 38)))))
```

## create patch

```
git checkout -b compile-rust
```

commit message:

```
Allow leading spaces for 'rust' regexp in compilation-mode (bug#82374)

* lisp/progmodes/compile.el
(compilation-error-regexp-alist-alist):
Allow leading spaces for 'rust' (bug#82374).
* etc/compilation.txt (rust style):
Two new errors with leading spaces.
* test/lisp/progmodes/compile-tests.el
(compile-test-error-regexps): Increment expected
compilation-num-errors-found.
(compile-tests--test-regexps-data): Two new error test cases for
'rust' with leading spaces.
```

M-x magit c c C-c C-c sign

```
(base) hoct2726@dinf-thock-02i:~/emacs[compilation-rust*]$ git format-patch master
0001-Allow-leading-spaces-for-rust-regexp-in-compilation-.patch
(base) hoct2726@dinf-thock-02i:~/emacs[compilation-rust]$ cat 0001-Allow-leading-spaces-for-rust-regexp-in-compilation-.patch 
From a6b5f9838e3bc6ddebd93fc6255fb997a2741dd2 Mon Sep 17 00:00:00 2001
From: Toby Dylan Hocking <toby.hocking@r-project.org>
Date: Thu, 3 Dec 2026 13:25:13 -0500
Subject: [PATCH] Allow leading spaces for 'rust' regexp in compilation-mode
 (bug#82374)

* lisp/progmodes/compile.el
(compilation-error-regexp-alist-alist):
Allow leading spaces for 'rust' (bug#82374).
* etc/compilation.txt (rust style):
Two new errors with leading spaces.
* test/lisp/progmodes/compile-tests.el
(compile-test-error-regexps): Increment expected
compilation-num-errors-found.
(compile-tests--test-regexps-data): Two new error test cases for
'rust' with leading spaces.
---
 etc/compilation.txt                  | 4 ++++
 lisp/progmodes/compile.el            | 4 +++-
 test/lisp/progmodes/compile-tests.el | 8 +++++++-
 3 files changed, 14 insertions(+), 2 deletions(-)

diff --git a/etc/compilation.txt b/etc/compilation.txt
index 4ac776b3ffc..361958400ec 100644
--- a/etc/compilation.txt
+++ b/etc/compilation.txt
@@ -766,6 +766,10 @@ unused-variable: Local variable `var` is assigned to but never used
 
 symbols: rust rust-panic
 
+  error: expected expression, found `}`
+    --> src/lib.rs:24:3
+   error[E0308]: arguments to this function are incorrect
+     --> src/lib.rs:33:3
 error[E0277]: `Foo` is not an iterator
   --> src/main.rs:4:16
 warning: borrow of packed field is unsafe and requires unsafe function or block (error E0133)
diff --git a/lisp/progmodes/compile.el b/lisp/progmodes/compile.el
index 14db65285ae..523400f13ac 100644
--- a/lisp/progmodes/compile.el
+++ b/lisp/progmodes/compile.el
@@ -436,7 +436,9 @@ compilation-error-regexp-alist-alist
 
     ;; This must precede the `gnu' rule or the latter would match instead.
     (rust
-     ,(rx bol (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
+     ,(rx bol
+          (* " ") ; leading spaces output in R/Python package builds.
+          (or (group-n 1 "error") (group-n 2 "warning") (group-n 3 "note"))
           (? "[" (+ (in "A-Z" "0-9")) "]") ":" (* nonl)
           "\n" (+ " ") "-->"
           " " (group-n 4 (+ nonl))        ; file
diff --git a/test/lisp/progmodes/compile-tests.el b/test/lisp/progmodes/compile-tests.el
index 7ccb204dae1..a17bfe57f71 100644
--- a/test/lisp/progmodes/compile-tests.el
+++ b/test/lisp/progmodes/compile-tests.el
@@ -397,6 +397,12 @@ compile-tests--test-regexps-data
      "unused-variable: Local variable `var` is assigned to but never used\n --> src/lib.py:7:5"
      1 5 7 "src/lib.py" error)
     ;; rust
+    (rust ; building a python/pyo3 package that calls rust: 2 leading spaces.
+     "  error: expected expression, found `}`\n    --> src/lib.rs:24:3"
+     1 3 24 "src/lib.rs" error)
+    (rust ; building an R/rextendr package that calls rust: 3 leading spaces.
+     "   error[E0308]: arguments to this function are incorrect\n     --> src/lib.rs:33:3"
+     1 3 33 "src/lib.rs" error)
     (rust
      "error[E0277]: `Foo` is not an iterator\n --> src/main.rs:4:16"
      1 16 4 "src/main.rs" error)
@@ -577,7 +583,7 @@ compile-test-error-regexps
                    1 15 5 "alpha.c")))
         (compile--test-error-line test))
 
-      (should (eq compilation-num-errors-found 113))
+      (should (eq compilation-num-errors-found 115))
       (should (eq compilation-num-warnings-found 37))
       (should (eq compilation-num-infos-found 38)))))
 
-- 
2.43.0
```

## create new bug

To create a new bug, I emailed `bug-gnu-emacs@gnu.org` and I got a reply with a link to the new bug page, [bug#82374](https://debbugs.gnu.org/cgi/bugreport.cgi?bug=82374).
It says "To reply to this bug, email your comments to 82374 AT debbugs.gnu.org."

## Conclusion

This page explained how to create a patch for Emacs.
Hopefully the proposed changes will be included in the next Emacs release.
