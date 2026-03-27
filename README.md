# RHOAI ServingRuntimes Collection

A curated collection of KServe ServingRuntime definitions and OpenShift Templates from various sources, versions, and deployments within the **Mass Open Cloud (MOC)** OpenShift environment. This repository serves as a reference library for AI model serving configurations across different RHOAI releases and custom implementations.

## Purpose

This repository collects and documents ServingRuntime templates to:
- Track evolution of OOTB (out-of-the-box) templates across RHOAI versions
- Compare upstream OpenDataHub templates with productized RHOAI versions
- Capture real deployed runtime configurations from MOC cluster namespaces
- Maintain custom templates for specialized use cases (newer model support, hardware variants, etc.)
- Provide reference implementations for creating new custom ServingRuntimes

## Repository Structure

### Version-Specific Collections

#### `cluster-templates-rhoai-2.25/`
Out-of-the-box templates exported from the MOC RHOAI 2.25.1 cluster (`redhat-ods-applications` namespace). These are the productized templates as deployed by the ModelController operator, complete with cluster metadata, ownerReferences, and UIDs.

**Source**: Live MOC OpenShift cluster
**RHOAI Version**: 2.25.1 (Self-Managed)
**Export Date**: March 2025

#### `cluster-servingruntimes-rhoai-2.25/`
Real instantiated ServingRuntime resources (not Templates) exported from user namespaces, primarily `ai-performance-profiling`. These show what deployed runtimes look like after the RHOAI dashboard creates them from templates.

**Use case**: Reference for debugging, understanding template expansion, and seeing working configurations.

#### `opendatahub-upstream-main/`
Upstream OpenDataHub templates from the [odh-model-controller](https://github.com/opendatahub-io/odh-model-controller) main branch (development/latest).

**Source**: `opendatahub-io/odh-model-controller` @ main
**vLLM Runtime Version**: v0.16.0
**Snapshot Date**: March 2025

**Note**: These represent the latest upstream changes, which may include features not yet available in productized RHOAI releases.

### Custom Templates

#### `custom-servingruntimes/`
Hand-crafted templates for specific models, newer runtime versions, or non-standard configurations:

- **`vllm-cuda-v15-runtime-template.yaml`** - Uses upstream `vllm/vllm-openai:v0.15.0` for newer model support beyond RHOAI OOTB templates
- **`vllm-qwen3-tts-omni-template.yaml`** - Specialized vLLM Omni runtime for Qwen3-TTS, includes model path symlinking to work around hardcoded directory expectations

### Reference Files

- **`cluster-templates-all.yaml`** - Single-file Kubernetes List export of all RHOAI 2.25 OOTB templates (snapshot)

## MOC Environment Context

The **Mass Open Cloud (MOC)** is a collaborative cloud computing initiative. This repository specifically targets:

- **Platform**: OpenShift cluster running RHOAI (Red Hat OpenShift AI)
- **Primary Testing Namespace**: `ai-performance-profiling`
- **Use Cases**: AI inference performance profiling, model serving benchmarks, GPU utilization testing
- **Hardware**: NVIDIA GPUs (A100, H100, V100)

## Quick Start

### Using an Existing Template

1. Choose a template from the appropriate version directory
2. Apply it to the `redhat-ods-applications` namespace:
   ```bash
   oc apply -f <template-file>.yaml -n redhat-ods-applications
   ```
3. The template will appear in the RHOAI dashboard under "Model Serving" → "Serving runtimes"

### Creating a Custom ServingRuntime

See **[CLAUDE.md](./CLAUDE.md)** for detailed instructions on:
- Required labels and annotations for dashboard discovery
- Template variable conventions (`{{.Name}}`)
- Container naming requirements (`kserve-container`)
- GPU shared memory configuration
- Image reference strategies

**Basic structure**:
```yaml
apiVersion: template.openshift.io/v1
kind: Template
metadata:
  labels:
    opendatahub.io/dashboard: 'true'
    opendatahub.io/ootb: 'true'
  annotations:
    openshift.io/display-name: "My Custom Runtime"
    opendatahub.io/modelServingSupport: '["single"]'
    opendatahub.io/apiProtocol: 'REST'
objects:
  - apiVersion: serving.kserve.io/v1alpha1
    kind: ServingRuntime
    # ... runtime spec
```

## Common Patterns

### Hardware Variants
- **vLLM**: Separate templates for CUDA (NVIDIA), ROCm (AMD), Gaudi (Intel), CPU, Spyre (IBM Power/Z)
- **Multi-node**: Ray cluster setup for distributed inference (`vllm-multinode-*.yaml`)

### Model Serving Modes
- **Single-model**: `multiModel: false` - One model per runtime pod (most templates)
- **Multi-model**: `multiModel: true` - ModelMesh mode with config-based model loading (OVMS)

### Image Strategies
1. **Operator variables**: `$(vllm-cuda-image)` - Resolved by ModelController from its configmap
2. **Red Hat registry**: `registry.redhat.io/rhoai/odh-vllm-cuda-rhel9@sha256:...` - Productized images
3. **Upstream tags**: `vllm/vllm-openai:v0.15.0` - Community images for latest features

## Documentation

- **[CLAUDE.md](./CLAUDE.md)** - Comprehensive technical documentation for AI assistants (detailed architecture, patterns, creation guide)
- This README - High-level overview and quick reference

## Contributing

When adding new templates to this collection:

1. **Version them appropriately** - Create directories like `cluster-templates-rhoai-X.Y` or `opendatahub-vX.Y`
2. **Document the source** - Add metadata comments or a README in the directory
3. **Preserve context** - Include namespace, export date, and any special configuration notes
4. **Update CLAUDE.md** - If introducing new patterns or architectural changes

## Related Resources

- [OpenDataHub Model Controller](https://github.com/opendatahub-io/odh-model-controller)
- [KServe Documentation](https://kserve.github.io/website/)
- [RHOAI Documentation](https://access.redhat.com/documentation/en-us/red_hat_openshift_ai_self-managed/)
- [vLLM Project](https://github.com/vllm-project/vllm)

---

**Last Updated**: March 2026
