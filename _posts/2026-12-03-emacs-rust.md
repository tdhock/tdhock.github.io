---
layout: post
title: Highlighting rust errors in compilation-mode
description: Another emacs patch
---

The purpose of this article is to explain the steps to submit a patch to emacs.

## Background: previous emacs patch submission

In March 2026, [I wrote about an issue in emacs compilation-mode](https://tdhock.github.io/blog/2026/emacs-compile/).
Usually, compilation-mode highlights compiler error messages, so that you can click on the error message to move to the line in the file which caused the error.
I was preparing a class about calling C++ functions from R and Python, and I noticed that on Ubuntu, using g++ to compile C++ code in a python package, there were errors that failed to highlight as expected in compilation-mode.
So I first found a work-around, to get it to work in my emacs.
Then I wrote a patch, so that the fix would be available by default in future emacs releases.
The patch was accepted, and available starting in Emacs 31.1 (Aug 2026).

## compilation-mode with rust

In Nov 2026, a PHD student suggested using Rust, so I wrote [an investigation about the feasibility using current tools](https://tdhock.github.io/blog/2026/rust-pkg/).
One product of that exploration is [the `isoreg_dp_rust` repo](https://github.com/tdhock/isoreg_dp_rust), which contains a Rust command line interface to call my dynamic programming algorithm for isotonic regression.
In that pure-Rust project, highlighting works in compilation-mode, as shown below.

![error hilite ok rust only](/assets/img/2026-12-03-emacs-rust/isoreg_dp_rust_error_hilite_ok.png)

