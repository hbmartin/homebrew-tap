# hbmartin Homebrew Tap

Homebrew formulae maintained by [Harold Martin](https://github.com/hbmartin).

## Install libfreenect2-metal

```sh
brew install hbmartin/tap/libfreenect2-metal
```

The formula installs the libfreenect2 shared library, public headers,
pkg-config metadata, and CMake package metadata. It provides the CPU and Metal
depth-processing pipelines and uses TurboJPEG for RGB decoding. A Kinect is
not required to install or test the package.

To build the current development branch instead of the pinned 0.3.0 source:

```sh
brew install --HEAD hbmartin/tap/libfreenect2-metal
```

Source builds require full Xcode because the Metal shader is compiled during
the build. Published Homebrew bottles contain the compiled shader and do not
need Xcode at installation time.

## Bottle provenance

Bottles built by same-repository pull requests are attested with GitHub build
provenance. After downloading a bottle from the release, verify it with:

```sh
gh attestation verify libfreenect2-metal-0.3.0_1.arm64_tahoe.bottle.tar.gz \
  --repo hbmartin/homebrew-tap \
  --signer-workflow hbmartin/homebrew-tap/.github/workflows/tests.yml
```

This verifies which repository, pull-request merge ref, and workflow built the
bottle. It is build provenance, not a bit-for-bit reproducibility guarantee.
Fork and Dependabot pull requests do not receive attestation write permissions,
so their bottles are not attested.

## Maintainer commands

```sh
brew install --build-from-source hbmartin/tap/libfreenect2-metal
brew test hbmartin/tap/libfreenect2-metal
brew audit --strict --online hbmartin/tap/libfreenect2-metal
brew style hbmartin/tap/libfreenect2-metal
```

Pull requests run Homebrew's `test-bot` workflow on Apple Silicon, Intel macOS,
and Linux syntax-check infrastructure. After a pull request is green, run the
`brew pr-pull` workflow with its pull-request number and reviewed head SHA to
publish its bottles.
