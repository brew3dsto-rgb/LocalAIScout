# Vidu S3 (shengshu-ai/Vidu-S3): checked 2026-12-13, REJECTED for the consumer-GPU tiers

Static audit only: nothing was installed or run. A static audit is not a guarantee.

- Repo: https://github.com/shengshu-ai/Vidu-S3 (created 2026-12-07, last push 2026-12-10, about 1,600 stars, 90 MB). Open-sourced real-time Avatar and Editing models. Weights: https://huggingface.co/GensPI/Vidu-S3 (licence "other"). Mini backbones are dense (19.2B and 12.8B listed for the two tasks); Pro backbones are MoE (132.8B and 125.0B total).
- Hardware per the README: Studio needs 8 NVIDIA GPUs (32 GB or more each recommended); the offline CLI needs 4 GPUs; 70-150 GB of disk. The attention wheels are prebuilt cp314/cu130 wheels hosted in the project's own GitHub release (sha256-pinned in requirements.txt).
- Licence: Vidu S3 Community Model License. Excluded Territories: European Union, United Kingdom, United States, Republic of Korea (use there needs separate written authorisation). Revenue threshold, "Vidu S3" attribution and an acceptable-use policy that forbids circumventing moderation systems.

## Findings
- The Studio asks for a DashScope (Alibaba Cloud) API key for its Director audio model: a hosted API, which breaks the fully-local rule.
- engine/runtime/moderation.py contains an optional YiDun (NetEase) content-moderation client for live streams (sends stream URLs to the vendor, disabled when no credential is set).
- Otherwise network is huggingface_hub weight downloads and local Unix-socket IPC.

## Verdict: rejected for these tiers (4-8 GPU requirement, hosted DashScope dependency in Studio, territory-restricted licence). A community single-GPU runtime exists: see the LocAvatar notes. A static audit is not a guarantee.
