name: Build TWRP for Blackview Tab 16 (Tab16_NEU)

on:
  workflow_dispatch:
    inputs:
      build_target:
        description: 'Make target'
        required: true
        default: 'vendorbootimage'
        type: choice
        options:
          - vendorbootimage
          - recoveryimage
      lunch_combo:
        description: 'Lunch combo'
        required: true
        default: 'twrp_Tab16_NEU-eng'

jobs:
  build:
    runs-on: ubuntu-22.04
    timeout-minutes: 180

    steps:
      - name: Free disk space
        run: |
          sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /opt/hostedtoolcache/CodeQL
          sudo apt-get clean
          df -h

      - name: Install build dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y \
            bc bison build-essential ccache curl flex g++-multilib gcc-multilib \
            git gnupg gperf imagemagick lib32ncurses5-dev lib32readline-dev \
            lib32z1-dev libelf-dev liblz4-tool libncurses5 libncurses5-dev \
            libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush \
            rsync schedtool squashfs-tools xsltproc zip unzip zlib1g-dev \
            python3 python-is-python3 cpio
          sudo curl -fsSL https://storage.googleapis.com/git-repo-downloads/repo -o /usr/local/bin/repo
          sudo chmod a+rx /usr/local/bin/repo

      - name: Set up swap (16 GB)
        run: |
          sudo fallocate -l 16G /swapfile
          sudo chmod 600 /swapfile
          sudo mkswap /swapfile
          sudo swapon /swapfile
          free -h

      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          path: repo_root

      - name: Initialize TWRP 12.1 minimal manifest
        run: |
          mkdir -p ~/twrp
          cd ~/twrp
          git config --global user.name "GitHub Actions"
          git config --global user.email "actions@github.com"
          repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
          repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

      - name: Copy device tree into TWRP source
        run: |
          mkdir -p ~/twrp/device/blackview/Tab16_NEU
          if ls repo_root/twrp_Tab16_NEU.zip.part_* 1> /dev/null 2>&1; then
            echo "Reassembling split zip archive..."
            cat repo_root/twrp_Tab16_NEU.zip.part_* > /tmp/twrp_Tab16_NEU.zip
            unzip -o /tmp/twrp_Tab16_NEU.zip -d ~/twrp/device/blackview/Tab16_NEU/
          else
            cp -r repo_root/* ~/twrp/device/blackview/Tab16_NEU/
          fi
          chmod +x ~/twrp/device/blackview/Tab16_NEU/vendorsetup.sh
          chmod +x ~/twrp/device/blackview/Tab16_NEU/recovery/root/system/bin/load_modules.sh
          ls -la ~/twrp/device/blackview/Tab16_NEU/
          ls -la ~/twrp/device/blackview/Tab16_NEU/prebuilt/

      - name: Build TWRP vendor_boot.img
        run: |
          cd ~/twrp
          export ALLOW_MISSING_DEPENDENCIES=true
          export LC_ALL=C
          source build/envsetup.sh
          lunch ${{ inputs.lunch_combo }}
          mka ${{ inputs.build_target }} -j$(nproc --all)

      - name: Check output image size
        run: |
          ls -lh ~/twrp/out/target/product/Tab16_NEU/*.img || true

      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: TWRP-Tab16_NEU-${{ inputs.build_target }}
          path: |
            ~/twrp/out/target/product/Tab16_NEU/vendor_boot.img
            ~/twrp/out/target/product/Tab16_NEU/boot.img
            ~/twrp/out/target/product/Tab16_NEU/recovery.img
          if-no-files-found: warn
