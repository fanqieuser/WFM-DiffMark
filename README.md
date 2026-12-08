# WFM-DiffMark

Research implementation of WFM-DiffMark for parameter-space
watermarking and robust ownership verification of diffusion models
under downstream fine-tuning.

## 1. Source structure

- wfm_diffmark/: WFM-DiffMark implementation
- third_party/stable_signature/: Stable Signature source snapshot
- environment.yml: Python environment
- LICENSES/: Third-party license
- THIRD_PARTY_NOTICES.md: Third-party attribution
- SOURCE_ORIGIN.txt: Upstream source information

## 2. Environment

Tested environment:

- Python 3.10.21
- PyTorch 2.0.1+cu118
- torchvision 0.15.2+cu118
- PyTorch Lightning 1.9.5

Create the environment:

    conda env create -f environment.yml
    conda activate stable_signature

Configure source paths:

    export STABLE_SIGNATURE_ROOT="$(pwd)/third_party/stable_signature"
    export WFM_PRIVATE_KEY_DIR="$HOME/.wfm_diffmark/private_keys"

    mkdir -p "$WFM_PRIVATE_KEY_DIR"
    chmod 700 "$WFM_PRIVATE_KEY_DIR"

## 3. Required external assets

Model checkpoints, datasets and pretrained model assets are
not included in this source release.

The default training loss is Watson-VGG in RGB mode.

It requires:

    third_party/stable_signature/src/loss/losses/rgb_watson_vgg_trial0.pth

This pretrained loss weight is intentionally not redistributed
in this package because it is not tracked in the upstream Git
commit and its separate redistribution permission has not
been independently established.

Obtain it from an authorized distribution and place it in the
directory above before running the default training configuration.

Other pretrained loss configurations may require their
corresponding weight files.

## 4. Secret management

Private watermark secrets must be stored outside the public
source directory.

Set WFM_PRIVATE_KEY_DIR to a private directory with restricted
permissions.

WFM_KEY_STR is an optional environment variable for supplying
a fixed watermark key. Do not commit it or expose it in logs.

## 5. Third-party software

Stable Signature source is included as a clean snapshot of:

https://github.com/facebookresearch/stable_signature

Commit:

c91217c06e953a4eaf270ef9de4a3939bcea3366

Its original license is CC BY-NC 4.0.
See LICENSES/STABLE_SIGNATURE_LICENSE.txt.

## 6. License status

The original code developed for WFM-DiffMark has not been assigned a separate open-source license. Making this repository publicly available does not, by itself, grant permission to copy, modify, distribute, or commercially use the original WFM-DiffMark code. Any broader permissions for use or redistribution must be explicitly granted by the relevant copyright holder(s).

## 7. Reproducibility

This package contains source code and environment information.

It does not contain private keys, experimental checkpoints,
generated images, experiment logs or datasets.
