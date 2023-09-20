# Build Guide

## Introduction

This page offers step by steps instructions on how to build the MediEvil Decompilation Project using your MediEvil 1 and 2 US PSX Bin/Cue files. 

## Getting started

These instructions are confirmed to work on WSL using Windows.

Exact operating System requirements currently unknown.

```bash
sudo apt-get update
sudo apt-get install -y git make gcc-mipsel-linux-gnu binutils-mipsel-linux-gnu clang clang-format python3 python3-pip p7zip-full
```

### Clone the repository

```bash
git clone https://github.com/DerpPrincess/medievil-decomp
cd medievil-decomp
```

### Update submodules

```bash
git submodule update --init --recursive
```

### Install python packages

```bash
pip3 install -r tools/requirements-python.txt
```

## Building steps

### Step One
TBA

### Step Two
TBA

### Step Three
TBA