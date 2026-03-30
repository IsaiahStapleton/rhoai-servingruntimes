# Custom ServingRuntimes

This directory contains hand-crafted OpenShift Templates for KServe ServingRuntimes that extend or replace the out-of-the-box (OOTB) templates provided by RHOAI. These custom templates are needed when the default RHOAI templates don't support specific models, newer runtime versions, or specialized configurations.

## Available Custom Templates

### 1. vllm-cuda-v15-runtime-template.yaml

**Purpose**: Provides vLLM v0.15.0 with CUDA support for newer models not yet supported by RHOAI OOTB templates.

**Key Features**:
- Uses upstream `vllm/vllm-openai:v0.15.0` image
- Supports newer models like:
  - Qwen3-coder-next
  - DeepSeek-v3.2
  - Minimax-m2.5
- Single-model serving (`multiModel: false`)
- NVIDIA GPU acceleration

**Why Custom**: RHOAI 2.25.1 OOTB templates ship with older vLLM versions that lack support for these newer model architectures. This template uses the upstream vLLM image to bridge the gap until Red Hat releases an updated official image.

**Resource Configuration**:
- No resource requests/limits specified (defaults to cluster policy)
- Requires NVIDIA GPUs
- Standard vLLM configuration with HOME and cache directories under `/tmp` for non-root execution

### 2. vllm-qwen3-tts-omni-template.yaml

**Purpose**: Specialized runtime for Qwen3-TTS multimodal text-to-speech models using vLLM-Omni v0.18.0.

**Key Features**:
- Uses `vllm/vllm-omni:v0.18.0` image with native `--task-type` support
- Configured for `CustomVoice` task type (configurable via `TASK_TYPE` env var)
- Single-model serving (`multiModel: false`)
- NVIDIA GPU acceleration
- 8Gi shared memory for GPU operations

**Why Custom**: The Qwen3-TTS model requires vLLM-Omni (a specialized fork) rather than standard vLLM, and the `--task-type` parameter is essential for TTS functionality. v0.18.0+ includes native task-type support, eliminating the need for model path symlink workarounds that were required in earlier versions.

**Resource Configuration**:
- **Requests**: 16Gi memory, 4 CPU, 1 GPU
- **Limits**: 32Gi memory, 8 CPU, 1 GPU
- **Shared Memory**: 8Gi (increase for larger models or multi-node setups)

**Configuration Options**:
- `TASK_TYPE`: Set to `CustomVoice` by default, can be changed for other Qwen3-TTS modes
- `EXTRA_ARGS`: Empty by default, can be used to pass additional vLLM arguments

## How to Use These Templates

### Apply to Cluster

Templates must be deployed to the `redhat-ods-applications` namespace for the RHOAI dashboard to discover them:

```bash
oc apply -f vllm-cuda-v15-runtime-template.yaml -n redhat-ods-applications
# or
oc apply -f vllm-qwen3-tts-omni-template.yaml -n redhat-ods-applications
```

### Select in RHOAI Dashboard

1. Navigate to **Data Science Projects** → Select your project
2. Go to **Models and model servers** → **Deploy model**
3. Under **Serving runtime**, the custom templates will appear alongside OOTB options:
   - "vLLM v0.15+ NVIDIA GPU ServingRuntime for KServe"
   - "vLLM-Omni Qwen3-TTS"

### Model Storage

Both templates expect models to be mounted at `/mnt/models` by KServe's model storage initializer. Supported model sources:
- S3-compatible storage
- HTTP/HTTPS URLs
- Persistent Volume Claims (PVCs)
- Hugging Face Hub (if credentials configured)

## Key Differences from OOTB Templates

1. **Pinned Upstream Images**: These templates use upstream vLLM images (`vllm/vllm-openai`, `vllm/vllm-omni`) rather than Red Hat registry images or operator-resolved variables like `$(vllm-cuda-image)`. This provides access to latest features but without Red Hat support.

2. **No Operator Management**: Unlike OOTB templates with `ownerReferences` to the ModelController, these custom templates are manually managed. They won't be automatically updated or reconciled by the operator.

3. **Specialized Configuration**: Each template is tuned for specific model families with appropriate environment variables, shared memory sizes, and runtime arguments.

## Template Structure

All templates follow this pattern to ensure dashboard compatibility:

**Template Metadata** (required labels/annotations):
- `opendatahub.io/dashboard: 'true'` - Makes visible in dashboard
- `opendatahub.io/ootb: 'true'` - Required for dashboard listing
- `opendatahub.io/modelServingSupport: '["single"]'` - Single or multi-model
- `opendatahub.io/apiProtocol: 'REST'` - REST or gRPC
- `opendatahub.io/model-type: '["generative"]'` - Model category

**ServingRuntime Metadata** (inner object):
- `openshift.io/display-name` - Name shown in dashboard
- `opendatahub.io/recommended-accelerators: '["nvidia.com/gpu"]'` - GPU requirements
- `opendatahub.io/dashboard: 'true'` - Dashboard visibility

**Container Requirements**:
- Container name MUST be `kserve-container` (KServe injects model storage here)
- Use `{{.Name}}` template variable for `--served-model-name` (populated at deploy time)
- Shared memory volume required for GPU workloads

## When to Create a New Custom Template

Create a custom template when:
- You need a newer runtime version than RHOAI provides
- You need a specialized runtime (like vLLM-Omni, vLLM-TPU, etc.)
- You need model-specific configurations (task types, custom args, etc.)
- You need different resource profiles than OOTB templates
- You're working with hardware not covered by OOTB templates (AMD ROCm, Intel Gaudi)

## Maintenance Notes

- **Version tracking**: Template names should include version numbers when targeting specific runtime versions
- **Documentation**: Update descriptions when changing images or configurations
- **Testing**: Test templates in non-production namespaces before applying to `redhat-ods-applications`
- **Cleanup**: Remove templates if they become obsolete (OOTB catches up, models no longer used, etc.)

## Related Documentation

- Main repository structure: See `/CLAUDE.md` at repository root
- RHOAI 2.25 OOTB templates: `../cluster-templates-rhoai-2.25/`
- Upstream OpenDataHub templates: `../opendatahub-upstream-main/`
- Template creation guide: See `Creating Custom ServingRuntime Templates` section in `/CLAUDE.md`
