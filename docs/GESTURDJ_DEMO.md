# GesturDJ: Music Generation on the NPU

Demo walkthrough and Q&A (45 minutes), followed by the publishing and outreach timeline (15 minutes).

GesturDJ generates music with the ACE-Step model, with the heavy part of the model running on a Qualcomm NPU. The board used is an IQ8 (the same silicon as VENTUNO Q). Gesture control is built as a separate pipeline that plugs into it.

## What you will see

1. A generated clip played back.
2. The architecture: what runs on the host and what runs on the NPU.
3. How the model was made to fit the NPU, and the accuracy gate that protects the output.
4. A run on the board.
5. NPU and CPU timings side by side.
6. Gesture recognition running on the board.

## Architecture

| Stage | Where it runs |
|---|---|
| Text preparation | Host |
| ACE-Step DiT, 24 blocks, every denoising step | **IQ8 NPU**, as six chained four-block batches |
| DCAE decoding | Host |
| Vocoder | Host |

A bridge ([`iq8_npu_bridge.py`](https://github.com/sreddygu/ACE-Step/blob/ae69f46c8a790e27937e89099a38fb805882dcda/acestep/iq8_npu_bridge.py)) moves live tensors through the chained NPU contexts. It stops if any tensor differs from the qualified shape.

## Quantization and the accuracy gate

Each four-block batch must reach cosine similarity >= 0.999 against a saved reference before it is used for audio.

| Blocks | Cosine | Result |
|---|---:|---|
| 0-3 | 0.99995 | pass |
| 4-7 | 0.99986 | pass |
| 8-11 | 0.99983 | pass |
| 12-15 | 0.99971 | pass |
| 16-19 | 0.99979 | pass |
| 20-23 (block 22 replaced) | 0.99992 | pass |

Block 22 was the hard one. It runs from a scale-32 replacement context, which passes its own single-block gate at 0.9999998830.

The gate also catches bad configurations. In the accuracy gate log, a mixed-precision context set scored cosine 0.99986 ("as good as fp16"), while an all-INT8 variant scored 0.763 and was rejected ("too lossy: do not generate a song"). Evidence: [accuracy gate log](../GesturDJ/evidence/iq8-run/npu-accuracy-gate.log), [status and numbers](../GesturDJ/ACE-Step/IQ8_NPU_WAV_STATUS.md).

## Results

| Run | Setting | Time |
|---|---|---|
| IQ8 NPU (DiT on NPU, rest on host) | 10.03 s clip, 27 steps | 552.8 s total; DiT 209.7 s, host decode 327.8 s |
| Snapdragon X Elite PC, CPU only | 10 s clip, 27 steps, bfloat16, 12 threads | 787.4 s |

The two runs use different machines and prompts, so read them as indicative, not as a controlled benchmark. Zero NPU external-abort events were recorded on the board after the NPU run.

Generated clips:
- `ace_step_iq8_10s_27steps_seed20261120.wav` (27 steps, quality baseline, 10.031021 s stereo 48 kHz)
- `ace_step_iq8_10s_4steps_seed20261120.wav` (4 steps, fast check)
- `ace_xelite_cpu_10s_27steps.wav` (CPU reference)

## Run it

From WSL, with the board connection set up as described in the [SSH runbook](../GesturDJ/ACE-Step/IQ8_SSH_RUNBOOK.md):

```bash
cd GesturDJ/ACE-Step
export IQ8_HOST='<board address>'
data/iq8/runner/run_iq8_controlmaster_wav.sh \
  data/outputs/ace_step_iq8_10s_27steps_seed20261120.wav 27 20261120
```

Use 4 steps for a quick check and 27 for quality. Before and after a run, confirm the board is healthy: `dmesg | grep -c 'external abort'` should print 0.

## Gesture control

Gestures are recognised by a small model trained with PyTorch, exported to ONNX and run with ONNX Runtime on the board, without PyTorch on the device. See [Run gesture recognition on VENTUNO Q](../GesturDJ/gesture_scripts/ventunoq.md). The board has no built-in motion sensor, so a sensor such as a Modulino on the Qwiic connector is attached. Connecting gesture events to the generation step and the live mixer is the next integration.

## Current limits

- Fixed output length of 10.031021 s.
- Instrumental only, guidance scale 1.0.
- Lyrics and variable-length prompts need new contexts to be exported and qualified.
- A 27-step run takes about 9 minutes, so clips are generated ahead of time and a 4-step run is used live.

## Questions we expect

- **Why instrumental and 10 seconds?** The NPU contexts are static: they accept one latent size and a six-token condition.
- **How do we know the NPU output is right?** Every batch is checked against a saved reference (cosine >= 0.999), and the WAV header and board health are checked after each run.
- **Why is the host still slow?** DCAE decoding and the vocoder run on the host and take more time than the DiT.
- **What is next?** Qualify longer clips and lyrics, move more stages onto the NPU, and wire gestures into the mixer.

## Part 2: publishing and outreach timeline

| When | What |
|---|---|
| Week 1 | Release readiness: license review of models and assets, secrets scan, clean-up of the repository history |
| Week 2 | Clean repository, quick-start README, two-minute demo video |
| Week 3 | Publish the code, then the two technical posts: [deployment guide](../GesturDJ/blogs/ace-step-iq8-npu-deployment-guide.md) and [validation guide](../GesturDJ/blogs/ace-step-iq8-npu-validation-guide.md) |
| Week 4 and on | Outreach: talk or livestream, community posts, and the VENTUNO Q story for the Academy content |

Dates to be agreed in this meeting.
