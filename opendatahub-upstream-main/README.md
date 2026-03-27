# OpenDataHub Upstream Templates (main branch)

## Source

- **Repository**: [opendatahub-io/odh-model-controller](https://github.com/opendatahub-io/odh-model-controller)
- **Branch**: `main` (development/latest)
- **Path**: `config/runtimes/`
- **Snapshot Date**: March 2026

## Version Information

- **vLLM Runtime Version**: v0.16.0 (as indicated by `opendatahub.io/runtime-version` annotation)
- **Commit**: Latest from main branch at time of snapshot

## Templates Included

- `hf-detector-template.yaml` - Hugging Face detector runtime
- `mlserver-template.yaml` - MLServer runtime
- `ovms-kserve-template.yaml` - OpenVINO Model Server with KServe
- `vllm-cpu-template.yaml` - vLLM CPU runtime
- `vllm-cpu-x86-template.yaml` - vLLM CPU x86 architecture
- `vllm-cuda-template.yaml` - vLLM CUDA-enabled GPU runtime (NVIDIA)
- `vllm-gaudi-template.yaml` - vLLM Intel Gaudi accelerator
- `vllm-multinode-template.yaml` - vLLM distributed multinode setup
- `vllm-rocm-template.yaml` - vLLM AMD ROCm GPU runtime
- `vllm-spyre-ppc64le-template.yaml` - vLLM PowerPC architecture (IBM Power)
- `vllm-spyre-s390x-template.yaml` - vLLM IBM s390x architecture (IBM Z)
- `vllm-spyre-x86-template.yaml` - vLLM x86 architecture variant

## Notes

These templates represent the **latest upstream development** and may include features, runtime versions, or configurations not yet available in productized RHOAI releases. Use these when you need:

- Newer vLLM runtime versions
- Experimental features being tested upstream
- Reference implementations before they land in RHOAI

For production MOC deployments, prefer the versioned `cluster-templates-rhoai-*` directories unless you specifically need bleeding-edge features.

## Updating This Collection

To refresh these templates from upstream:

```bash
cd opendatahub-upstream-main/
for file in *.yaml; do
  [[ "$file" == "README.md" ]] && continue
  curl -O "https://raw.githubusercontent.com/opendatahub-io/odh-model-controller/main/config/runtimes/$file"
done
```

Update the snapshot date and version information in this README after refreshing.
