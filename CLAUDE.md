# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A version-controlled collection of KServe ServingRuntime definitions and OpenShift Templates from multiple sources, versions, and deployments within the Mass Open Cloud (MOC) OpenShift environment. This repository serves as a reference library tracking the evolution of model serving configurations across RHOAI releases, upstream OpenDataHub, and custom implementations.

There are no build commands, tests, or application code here -- this is purely Kubernetes/OpenShift YAML configuration for AI inference serving.

## Repository Organization

The repository is organized into version-specific collections and custom templates:

### Version-Specific Collections

**`cluster-templates-rhoai-2.25/`** -- Out-of-the-box (OOTB) templates exported from the live MOC RHOAI 2.25.1 cluster. These are `template.openshift.io/v1` Templates from the `redhat-ods-applications` namespace, owned by the `ModelController` operator. They contain full cluster metadata (UIDs, resourceVersions, ownerReferences). Do not modify these unless deliberately overriding an OOTB template -- the operator will reconcile them back on the cluster.

**`cluster-servingruntimes-rhoai-2.25/`** -- Instantiated `ServingRuntime` resources (not Templates) exported from user namespaces like `ai-performance-profiling`. These show what deployed runtimes actually look like after a user creates an InferenceService through the dashboard. They carry annotations like `opendatahub.io/template-name` linking back to which template spawned them. Useful for debugging and understanding template expansion.

**`opendatahub-upstream-main/`** -- Upstream OpenDataHub templates from the [odh-model-controller](https://github.com/opendatahub-io/odh-model-controller) repository's main branch (development/latest). These represent the latest upstream changes, which may include features not yet in productized RHOAI releases. Current snapshot uses vLLM runtime v0.16.0.

### Custom Templates

**`custom-servingruntimes/`** -- Hand-crafted templates for specific models, newer runtime versions, or non-standard configurations. These are the primary files to create and edit when the OOTB templates don't meet your needs. Key differences from cluster templates:
- They omit cluster-specific metadata (no UIDs, resourceVersions, ownerReferences)
- Some use image placeholder variables like `$(vllm-cuda-image)` (resolved by the operator at deploy time), while others pin specific image tags or digests
- The `vllm-cuda-v15-runtime-template.yaml` uses the upstream `vllm/vllm-openai:v0.15.0` image for newer model support beyond RHOAI OOTB templates
- The `vllm-qwen3-tts-omni-template.yaml` uses vLLM Omni specifically for Qwen3-TTS, includes model path symlinking to work around hardcoded directory expectations

### Reference Files

**`cluster-templates-all.yaml`** -- A single-file Kubernetes List export of all RHOAI 2.25 OOTB templates. This is a snapshot, not a source of truth.

## When Working with Different Versions

- **To compare RHOAI vs upstream**: Diff files between `cluster-templates-rhoai-2.25/` and `opendatahub-upstream-main/`
- **To add a new version**: Create a new directory like `cluster-templates-rhoai-X.Y/` or `opendatahub-vX.Y/`, include a README with source metadata
- **To reference deployed state**: Check `cluster-servingruntimes-rhoai-2.25/` for how templates actually expand in production
- **To create new templates**: Work in `custom-servingruntimes/` and follow the patterns below

## How to Create a Custom ServingRuntime Template

A custom template must be an OpenShift Template (`template.openshift.io/v1`) wrapping a KServe `ServingRuntime` (`serving.kserve.io/v1alpha1`). The structure matters -- the dashboard discovers and renders templates based on specific annotations and labels.

### Required Labels (on the Template metadata)

```yaml
labels:
  opendatahub.io/dashboard: 'true'    # Makes it visible in the RHOAI dashboard
  opendatahub.io/ootb: 'true'         # Required for the dashboard to list it
```

### Required Annotations (on the Template metadata)

```yaml
annotations:
  description: <short description>
  openshift.io/display-name: <name shown in RHOAI dashboard>
  opendatahub.io/modelServingSupport: '["single"]'   # or '["multi"]' for multi-model
  opendatahub.io/apiProtocol: 'REST'                  # REST or gRPC
  opendatahub.io/model-type: '["generative"]'         # or '["predictive"]'
```

### Required Annotations (on the inner ServingRuntime metadata)

```yaml
annotations:
  openshift.io/display-name: <display name>
  opendatahub.io/recommended-accelerators: '["nvidia.com/gpu"]'
labels:
  opendatahub.io/dashboard: 'true'
```

### The `{{.Name}}` Template Variable

KServe injects the InferenceService name at deploy time. Use it in container args:
- vLLM: `--served-model-name={{.Name}}`
- OVMS: `--model_name={{.Name}}`
- MLServer: env var `MLSERVER_MODEL_NAME: '{{.Name}}'`

### Container Naming Convention

The main inference container MUST be named `kserve-container`. KServe uses this name to inject model storage initializer sidecars and mount the model at `/mnt/models`.

### Image References

Two patterns exist:
1. **Operator-resolved variables**: `$(vllm-cuda-image)`, `$(ovms-image)` -- the ModelController resolves these from its config. Use when creating templates the operator will manage.
2. **Pinned images**: Either Red Hat registry digests (`registry.redhat.io/rhoai/odh-vllm-cuda-rhel9@sha256:...`) or upstream tags (`vllm/vllm-openai:v0.15.0`). Use pinned images for custom runtimes that need a specific version not yet in the operator's image map.

### Shared Memory for GPU Workloads

GPU-based runtimes (vLLM, OVMS with GPU) need a shared memory volume. Always include:

```yaml
volumes:
  - name: shm
    emptyDir:
      medium: Memory
      sizeLimit: 2Gi    # 8-12Gi for multi-node or large models
volumeMounts:
  - name: shm
    mountPath: /dev/shm
```

### Applying a Custom Template to the Cluster

```bash
oc apply -f my-template.yaml -n redhat-ods-applications
```

Templates must be in the `redhat-ods-applications` namespace for the RHOAI dashboard to discover them. After applying, the template appears in the dashboard's "Serving runtimes" list when deploying a model.

## Key Architectural Patterns

**Single-model vs Multi-model**: Most runtimes use `multiModel: false` (one model per runtime pod). The exception is OVMS in ModelMesh mode (`cluster-templates/ovms.yaml`) which uses `multiModel: true` with a `builtInAdapter` and loads models via a config file rather than `/mnt/models`.

**vLLM variants**: The repository contains templates for multiple hardware targets (CUDA/NVIDIA, ROCm/AMD, Gaudi/Intel, CPU, Spyre/IBM) and deployment modes (single-node, multi-node with Ray). The multi-node template includes a `workerSpec` with Ray cluster setup, health probes checking ray node counts, and TLS configuration for inter-node communication.

**Non-standard model path workarounds**: Some models (e.g., Qwen3-TTS) expect a specific directory structure. The omni runtime template uses a shell script entrypoint that symlinks `/mnt/models` into the expected path (`/tmp/Qwen/${HF_MODEL_NAME}`). This pattern is necessary when a model's code hardcodes relative import paths.

**Environment variable conventions**: Writable dirs must be under `/tmp` since containers run as non-root. Common env vars: `HF_HOME=/tmp/hf_home`, `HOME=/tmp`, `NUMBA_CACHE_DIR=/tmp/numba_cache`.

## MOC-Specific Context

The **Mass Open Cloud (MOC)** is a collaborative cloud computing initiative. This repository targets the MOC OpenShift cluster environment:

- **RHOAI Version**: 2.25.1 (Self-Managed)
- **Primary Testing Namespace**: `ai-performance-profiling` - Used for performance testing of inference workloads
- **Hardware Available**: NVIDIA GPUs, Intel Gaudi accelerators, AMD ROCm GPUs, IBM Power/Z architectures
- **Use Cases**: AI model serving, inference performance profiling, GPU utilization benchmarking

The repository's purpose within the MOC context is to:
1. Track OOTB templates across RHOAI version upgrades
2. Compare upstream OpenDataHub innovations against productized releases
3. Document custom templates needed for MOC-specific workloads
4. Capture real-world deployed configurations for troubleshooting and reference

The `cluster-servingruntimes-rhoai-2.25/` directory captures actual deployed runtimes from the `ai-performance-profiling` namespace, providing concrete examples of what working configurations look like after the dashboard and operator have processed a template.
