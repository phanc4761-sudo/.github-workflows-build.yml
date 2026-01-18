.github/workflows/build.yml.name: Build A035F Kernel with SukiSU Ultra + SUSFS

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-22.04

    steps:
      - name: Setup build environment
        run: |
          sudo apt update
          sudo apt install -y git bc bison flex libssl-dev make \
            libc6-dev libncurses5-dev libncursesw5-dev \
            clang lld llvm gcc g++ python3

      - name: Clone kernel source
        run: |
          git clone --depth=1 https://github.com/TARKZiM/android_kernel_samsung_sm_a035f.git kernel

      - name: Clone SukiSU Ultra
        run: |
          git clone https://github.com/SukiSU-Project/SukiSU-Ultra.git suki

      - name: Clone SUSFS
        run: |
          git clone https://github.com/SukiSU-Project/susfs.git susfs

      - name: Patch kernel with SukiSU + SUSFS
        run: |
          cd kernel
          bash ../suki/setup.sh .
          bash ../susfs/setup.sh .

      - name: Build kernel
        run: |
          cd kernel
          export ARCH=arm64
          export SUBARCH=arm64
          export CC=clang
          make a035f_defconfig
          make -j$(nproc)

      - name: Pack result
        run: |
          mkdir -p out
          cp kernel/arch/arm64/boot/Image.gz-dtb out/ || true
          cp kernel/arch/arm64/boot/Image out/ || true

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: a035f-kernel
          path: out
