---
title: fastgpu
description: A Rust CLI, available on npm, for persistent RunPod GPU workspaces, remote development, model inference and automation.
image: /images/projects/fastgpu-logo.svg
path: projects/fastgpu/README.md
publishedAt: 2026-11-19
---

<h1><img class="product-logo" src="/images/projects/fastgpu-logo.svg" alt="fastgpu" width="852" height="260" /></h1>

**Your remote GPU, in your local workflow.**

I built fastgpu to make a cloud GPU feel like an extension of my computer. It brings RunPod compute, persistent storage, SSH, local VS Code and model inference into one command-line workflow. Keep using your own tools and training scripts; fastgpu handles the environment around them.

[Get started on GitHub](https://github.com/opertifelipe/fastgpu) · [Read the CLI manual](https://github.com/opertifelipe/fastgpu/blob/main/docs/manual.md)

## Keep your workspace. Choose your compute.

- **Return to your work.** Projects, datasets, checkpoints and model caches live on a RunPod Network Volume and remain available when you recreate the GPU Pod.
- **Work from your computer.** Open a remote terminal or a project in local VS Code with Remote - SSH. Move files with explicit push and pull commands backed by rsync.
- **Serve your models locally.** Deploy compatible models with llama.cpp, Ollama or vLLM, then reach the remote inference API through an SSH tunnel on localhost.
- **Control the lifecycle.** Preview startup with a dry run, set an hourly compute price cap and explicitly terminate the Pod when you finish.

GPU selection considers availability in the volume's data center, memory and CUDA requirements, the selected size band and the configured price cap. `fastgpu regions` lists data centers, storage tiers and GPU availability. `fastgpu balance` reports account credit, while `fastgpu cost` reports the selected Pod's hourly compute rate. The price cap applies to new compute, with storage billed separately; it is not a total spending limit. Closing a terminal or VS Code leaves the Pod running; `fastgpu down` terminates it while retaining the Network Volume.

## From a workspace to an experiment

Install the public [npm package](https://www.npmjs.com/package/fastgpu):

```sh
npm install -g fastgpu
fastgpu --version
fastgpu --help
```

The package contains a precompiled Linux x86-64 executable and requires glibc 2.36 or newer and Node.js 22.15+ within the 22.x series, or Node.js 24+. macOS, Windows, ARM64 and Alpine/musl are currently unsupported. Update with `npm install -g fastgpu@latest`. Building from source remains an option with Rust 1.91+, Cargo, a C toolchain and make; see the [installation guide](https://github.com/opertifelipe/fastgpu/blob/main/docs/manual.md#installation).

Remote work requires a RunPod account, API credentials, a Network Volume, OpenSSH and rsync. After [configuring credentials](https://github.com/opertifelipe/fastgpu/blob/main/docs/manual.md#credentials-and-first-setup), select your volume and start a workspace:

```sh
fastgpu volumes list
fastgpu init --volume ID_OR_NAME --image felipeoperti/fastgpu-workspace:0.3.0
fastgpu up --small --dry-run
fastgpu up --small --max-price 1.50
fastgpu doctor --remote
fastgpu shell
fastgpu code
```

Replace `ID_OR_NAME` with your volume's ID or unique name. `up` starts or reuses the environment without downloading models or starting inference. Run training with your preferred framework and save outputs on persistent storage. Transfer files explicitly with `fastgpu push` and `fastgpu pull`; `home:` addresses the persistent home and `vol:` the volume root.

## Models when you need them

Browse the preset catalog locally, without credentials or a running Pod, then deploy a model when ready:

```sh
fastgpu model available
fastgpu deploy qwen3.8-27b --context 16384
```

The first deployment downloads and verifies the preset; later deployments reuse the verified file on the volume. `fastgpu model pull` downloads a preset separately, and `fastgpu model list` lists installed GGUF files. Preset downloads use pinned revisions, resumable transfers and size/SHA-256 verification.

Your own persistent GGUF files can be served through llama.cpp or compatible Ollama imports; vLLM also supports compatible checkpoints and Hugging Face IDs. Deployment waits for readiness and exposes the API through an SSH tunnel, on `http://127.0.0.1:8080` by default. Model format, context length and GPU memory determine which deployments fit. One managed inference service runs at a time; changing its model or engine replaces it. See [models and inference](https://github.com/opertifelipe/fastgpu/blob/main/docs/manual.md#models-and-inference) for engine-specific requirements.

## Automation and AI agents

The global `--json` flag returns one result object on stdout, with structured results in `data`, command text in `output` and stable error codes on failure. JSON mode runs without prompts. `--timeout` bounds the local operation, while diagnostics and periodic heartbeats go to stderr.

```sh
fastgpu --json config
fastgpu --json --timeout 120 status
```

A timeout can leave compute or remote jobs running. Inspect `status`, `pods` and `recover` before retrying, and release compute explicitly with `down`. `undeploy` stops inference while leaving the Pod running. The [automation reference](https://github.com/opertifelipe/fastgpu/blob/main/docs/manual.md#automation-and-ai-agents) defines the output contract and recovery workflow.

## How it is built

A Rust executable provides both the local CLI and the remote worker. Clap defines the command interface, Serde handles configuration and deployment manifests, Reqwest with rustls talks to RunPod, and Tokio coordinates asynchronous work. OpenSSH and rsync provide connections, tunnels and transfers.

The Docker image packages the worker and inference tools on Ubuntu with CUDA. Software lives in the image; the persistent home directory, repositories, weights and caches live on the attached volume. This separation lets a replacement Pod reuse the workspace. Model deployment passes configuration to the remote worker, which manages inference through Supervisor and checks readiness before the local client opens its tunnel.

The npm launcher replaces itself with the bundled executable, preserving terminal behavior, signals and exit codes. The [release workflow](https://github.com/opertifelipe/fastgpu/blob/main/.github/workflows/publish-npm.yml) checks Rust, builds the binary on Debian Bookworm, tests npm installation and publishes with provenance through npm trusted publishing. npm distribution versions advance independently of the CLI/worker compatibility version; updating the local package does not update an existing Pod's image.

## Verification and source

The repository includes Rust tests for GPU selection, dry runs, lifecycle and storage protections, deployment validation, model verification, SSH workflows and JSON output, using local API and process fixtures. `make test` runs formatting checks, Rust tests and Clippy; `make test-npm` exercises the launcher and offline archive installation. The [validation record](https://github.com/opertifelipe/fastgpu/blob/main/docs/manual.md#validation-and-current-limits) describes a live RunPod check with Qwen through llama.cpp at a 16,384-token context, and identifies the GPU, engine and workflow combinations it does not cover. Training remains in your own scripts; automatic training, model conversion and automatic shutdown are outside the CLI's current scope.

fastgpu is my personal open-source project, licensed under GPL-3.0-only. Explore the [source repository](https://github.com/opertifelipe/fastgpu) and [design decisions](https://github.com/opertifelipe/fastgpu/blob/main/DESIGN.md).
