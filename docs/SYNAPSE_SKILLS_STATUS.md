# Synapse Skills: status

A short, shareable summary of the Synapse Skills work: what exists, what has been verified, what is open, and what is needed from other teams.

## Summary

Synapse Skills packages engineering know-how as reusable skills that an AI agent can use. A skill is a small, reviewed package: instructions, the tools it may use, and the evidence that it works. 16 skills are catalog-ready and pass the automated Skills Hub checks.

## Approach

- Docs are the source of truth.
- Deterministic operations belong in tools.
- Skills add reasoning and orchestration on top of tools.

## What exists

| Item | Detail |
| --- | --- |
| Catalog | 16 skills across shared, AURA, EdgeAgent, GesturDJ, RoboAgent and VSaaS |
| Generator and validator | `tools/skills_hub_manifest.py` builds and checks every `skills.json` |
| Single inventory | [`dev-rel-skills.json`](../dev-rel-skills.json) lists every skill in one file |
| Triggers | 6 board-side skills surface after the matching Hub tool runs |
| Quality bar | Plain-language names, at least 6 use cases with example prompts, no internal terms, compatibility declared only where evidence supports it |

Run the check with `python tools/skills_hub_manifest.py --check`.

## Skill map

Every skill in [`dev-rel-skills.json`](../dev-rel-skills.json), grouped by project. Dashed arrows show which Skills Hub tool surfaces a skill once it completes (6 of 16 skills have a trigger). Generated from the per-project `skills.json` files.

```mermaid
flowchart LR
  get_active_device{{"get_active_device"}}
  validate_ssh_connection{{"validate_ssh_connection"}}
  subgraph shared["shared (3)"]
    release_bundle_preparation["Public Release Bundle Preparation"]
    public_asset_license_review["Public Asset License Review"]
    device_readiness["Hardware Target Readiness Check"]
  end
  subgraph AURA["AURA (1)"]
    on_device_ai_agent_setup["AURA On-Device Agent Setup"]
  end
  subgraph EdgeAgent["EdgeAgent (1)"]
    edge_agent_runtime_setup["EdgeAgent Local LLM Agent Setup"]
  end
  subgraph GesturDJ["GesturDJ (8)"]
    audio_output_integration["Board Audio Output Latency Check"]
    gesturdj_build_journey["GesturDJ Gesture-to-Music Build Guide"]
    gesture_dataset_preparation["Gesture Dataset Preparation"]
    gesture_model_training_and_evaluation["Gesture Model Training and Evaluation"]
    model_export_and_deployment["Gesture Model ONNX Export and Packaging"]
    music_model_npu_deployment["Music Model NPU Readiness Check (IQ8)"]
    npu_quantization_and_accuracy_gating["NPU Quantization Accuracy Gate"]
    on_device_gesture_validation["On-Device Gesture Model Validation"]
  end
  subgraph RoboAgent["RoboAgent (2)"]
    roboagent_run_model["Run a QNN Model on Windows on Snapdragon"]
    roboagent_setup["ExecuTorch QNN Build Setup on Windows on Snapdragon"]
  end
  subgraph VSaaS["VSaaS (1)"]
    vision_model_validation["Edge Vision Model Validation"]
  end
  get_active_device -.->|suggest-install| device_readiness
  get_active_device -.->|suggest-install| on_device_ai_agent_setup
  validate_ssh_connection -.->|suggest-install| edge_agent_runtime_setup
  get_active_device -.->|suggest-install| music_model_npu_deployment
  validate_ssh_connection -.->|suggest-install| on_device_gesture_validation
  get_active_device -.->|suggest-install| vision_model_validation
```

## Verification

Every project was run on a PC and, where relevant, on a real Qualcomm IQ8 board. Results are recorded in [VERIFICATION.md](VERIFICATION.md). Running the projects found real bugs, for example a wake-word train/inference mismatch (recall rose from 3% to 98%). A reusable lesson: YOLOv8 needs w8a16 on the NPU, because w8a8 loses class scores.

## Integration with Dragon Genie (proposed, not final)

1. Projects author `skills.json`; the generator and validator keep them consistent.
2. [`dev-rel-skills.json`](../dev-rel-skills.json) is submitted as the single inventory.
3. Changes go in by pull request; compatibility and ownership map to registry fields.
4. The registry stays central, with delivery through public or customer channels.

The exact intake format and the P1/P2/P3 exchange model are open.

## Known gaps

- Only 6 of 16 skills have triggers. The Hub offers three tools, and the guide warns against loose triggers.
- `sdks` is empty on purpose. The only SDK ids available belong to IM SDK, which these skills do not use.
- AURA's `multimodal-event-pipeline` and `on-device-action-validation` are unlisted, because they depend on `evidence-and-compatibility`, which is not in the catalog.
- Qwen3-4B on the IQ8 NPU reboots the board on load. The cause is unknown.
- Gemma-4-E4B has no downloadable NPU package for this chip.
- `portfolio/validate_synapse_catalog.py` fails on `main`. The cause is the validator and its catalog, not the skills.
- Lab credential rotation and a git-history decision are still open.

## Asks

1. Skills Hub team: confirm that the compatibility ids resolve, then the catalog PR can be submitted.
2. Dragon Genie team: agree the intake format and ownership model.
3. Leadership: decide the P1/P2/P3 tagging approach, and whether to rewrite git history.

## Likely questions

- **Why not only tools?** Tools are deterministic. Skills decide when and how to combine them, and carry the evidence.
- **How do skills avoid going stale?** The check regenerates and validates every manifest, and fails if [`dev-rel-skills.json`](../dev-rel-skills.json) is out of date.
- **How does this reach customers?** The registry is central; the delivery path is still open.
