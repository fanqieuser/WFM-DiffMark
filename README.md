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

## 3. Command-line interfaces

Check training options:

    python wfm_diffmark/finetune_ldm_decoder_wfm.py --help

    python wfm_diffmark/finetune_ldm_decoder_clean_objective.py --help

    python wfm_diffmark/finetune_ldm_decoder_stage8.py --help

Check parameter watermark tools:

    python wfm_diffmark/embed_parameter_wm.py --help

    python wfm_diffmark/verify_parameter_wm.py --help

## 4. Required external assets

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

## 5. Secret management

Private watermark secrets must be stored outside the public
source directory.

Set WFM_PRIVATE_KEY_DIR to a private directory with restricted
permissions.

WFM_KEY_STR is an optional environment variable for supplying
a fixed watermark key. Do not commit it or expose it in logs.

## 6. Third-party software

Stable Signature source is included as a clean snapshot of:

https://github.com/facebookresearch/stable_signature

Commit:

c91217c06e953a4eaf270ef9de4a3939bcea3366

Its original license is CC BY-NC 4.0.
See LICENSES/STABLE_SIGNATURE_LICENSE.txt.

## 7. License status

The original Stable Signature license remains applicable to
the included third-party components.

No separate license for the WFM-DiffMark-authored code has
been assigned in this package. Authors should specify an
appropriate license before granting broader reuse rights.

## 8. Reproducibility

This package contains source code and environment information.

It does not contain private keys, experimental checkpoints,
generated images, experiment logs or datasets.
