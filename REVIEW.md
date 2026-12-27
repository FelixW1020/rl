# Review: refactor/llm-token-masks (second pass)

Reviewed at f49bdbe22 against merge-base 2a377885b. The one issue this pass
found (packed scoring under eager attention) is now fixed in ec9a0cacd, the
amended "[BugFix] Score attended positions consistently across Transformers
inputs" commit. The GPU and vLLM checks below ran on ec9a0cacd.

**Verdict: ready.** The four issues from the first review are fixed, and the
Transformers consolidation is complete. What remains are notes for the PR
description, nits, and issues that are the same on main.

## Fixed since the first review (verified)

- Multi-turn `prefer_tokens` rollouts: a 3-step
  `ChatEnv(input_mode="history", with_tokenizer=True)` rollout passes for
  `pad_output` True/False and `prefer_tokens` True/False. Tokens and text modes
  pass too.
- Text scoring after re-tokenization (3 rollout tokens, 2 after re-encoding)
  warns, drops the stale assistant mask, and returns log-probs like main.
- `KLRewardTransform(assistant_only=True)` counts only the current reply, so
  NaN prompt scores from vLLM no longer reach the KL.
- `test_grpo_uses_configured_masks` passes in bf16.
- Cleanup items: one Transformers scoring path (`_score_tokens`), one default
  assistant mask (`_token_batch`), one unpad helper (`_unpad_tokens`), the mask
  provenance rule is written down in `_token_inputs`, `tokens_key` follows the
  wrapper config in `_get_sft_dist`, tensors are created under
  `torch.device(...)`, and the commit messages are ASCII.
- Also fixed, already broken on main: packed scoring (`pad_model_input=False`)
  was not causal. On main, log-probs were off by about 18 nats per token in
  tokens, text and history modes. The branch matches per-row forward passes
  to 1e-4 under both sdpa and eager attention.
- Packed scoring under eager attention (found in this pass, fixed in
  ec9a0cacd): `_pack_sequences` passed a boolean 4D mask, which transformers
  forwards unchanged. Eager attention adds the mask to the scores, so True and
  False became +1 and +0 and packed rows attended across rows and to future
  tokens (log-probs off by 14.5 in fp32, `get_dist` logits by 14.0). The mask
  is now additive in the model dtype, which sdpa also accepts with unchanged
  results. `test_packing_respects_token_positions` now runs under sdpa and
  eager, and its eager cases fail without the fix.

## Call out in the PR description

Neither change is a regression. The first makes the mask match its
documentation, and the second fixes wrong values.

- **The assistant mask now covers earlier assistant turns.** History
  generation labels every assistant turn in `all_assistant_mask`. That is what
  `Masks` documents ("the tokens that are produced by the assistant") and what
  the chat template returns. On main, vLLM marked only the new reply and
  Transformers wrote no mask, so the rollout mask disagreed with the mask the
  trainer rebuilds from the chat template. GRPO training does not change: in a
  2-turn vLLM history rollout, `GRPOLoss(masking_strategy="rlhf")` trains the
  same tokens on main and the branch (both replies at step 1), because the
  trainer's mask already covered both replies and vLLM returned finite prompt
  log-probs. `KLRewardTransform(assistant_only=True)` strips the prompt itself
  and counts the same positions as main. Only code that reads the generation
  mask directly sees the difference.
- **Log-prob values change, because they were wrong.** Packed scoring numbers
  change (see above). On main, Transformers generation recorded 0 for the
  first generated token, so the first GRPO update saw ratios of 0.30 and 0.94
  on that token instead of 1.0. The branch matches re-scoring exactly. Summed
  response log-probs change for every Transformers generation.

## Nits (no action needed)

- In history generation, `prompt["input_ids"].device != self._device` is always
  True when `device` was given as a string (`torch.device("cpu") != "cpu"`).
  The extra `.to()` is a no-op, and the check is skipped when no device is
  given.
- With tensordict 0.15, `KLRewardTransform` on dense `pad_output=False`
  batches warns about the TensorDict 0.17 `as_list` change from two `get`
  calls on main, and the branch's new `get` calls add two more. tensordict
  0.16.2 does not warn.
- With `pad_model_input=True`, the first attended token of a left-padded row
  gets logits from a pad position, while packing now zeros them.
  `_get_generic_dist` includes that token, so generic scores differ by path on
  that one token. Padded scoring gives the same values as main, and neither
  value is meaningful for a token with no context.

## Still outside this branch (same on main)

- Transformers history generation with the Qwen tokenizer duplicates the user
  turn: `history.full` is `[user, user, assistant]`.
- History batches whose rows have different message counts fail in
  `LazyStackedTensorDict.unbind` ("zip() argument 2 is longer than argument
  1"). Token batches with different lengths also fail in
  `IncrementalTokenizer` and `ChatEnv._reset_tokens`.
- `get_dist` with `pad_output=False` fails to stack the ragged logits.
- **GRPO on vLLM history rollouts fails in the loss.** With
  Qwen2.5-0.5B-Instruct, vLLM history generation keeps a literal `<|im_end|>`
  at the end of the assistant message content. A history-mode Transformers
  training wrapper renders that history with the chat template, which adds
  another `<|im_end|>\n`, so the trainer's sequence is 2 tokens longer than the
  rollout's. `GRPOLoss(masking_strategy="rlhf")` raises
  `Shape mismatch ... [1, 34] != [1, 32]` on main and the branch, already on
  the first step. The GRPO example uses this combination with
  `reasoning=True`. This was reproduced with `ChatEnv`, not with the full
  GSM8K script.
- **`KLRewardTransform` with `pad_output=False` fails on rows of different
  lengths.** Main fails inside the transform, reading the ragged assistant
  mask without `as_list`. The branch computes the penalty on exactly each
  row's reply, but `env.rollout` then fails to stack the nested `kl_penalty`
  (`aten::stack` has no nested-tensor kernel). With `pad_output=True`, main
  and the branch count the same positions.
- **Packing with `flash_attention_2` fails.** On the GPU (transformers'
  `kernels-community/flash-attn2` fallback), padded scoring works and matches
  sdpa and eager, but packed scoring raises
  `RuntimeError: ... cu_seqlens_q must have 1 dimensions, got 3` on main and
  the branch. Flash expects a 2D padding mask, not the custom 4D packed mask.
  The GRPO configs use flash with packing off, so the examples do not hit it.
  Flash would likely need `attention_mask=None` with the restarting
  `position_ids` (not tried).
- **Earlier replies are trained again at each later step.** With `rlhf`
  masking, a multi-turn GRPO sample includes the earlier replies under the
  assistant mask, so each earlier reply gets gradient again at every later
  step, with that step's advantage. Main does the same, because the trainer
  rebuilds the mask from the chat template. If that is not intended, it is a
  change to the loss.
- `SFTLoss` and the distillation loss still hard-code `("masks", ...)`
  (`torchrl/objectives/llm/sft.py:348`,
  `torchrl/objectives/llm/distillation.py:360`).

## How this was checked

- CPU: transformers 5.27, Qwen/Qwen2.5-0.5B, fp32 unless noted.
- `test/llm/test_wrapper.py` and `test/llm/test_llm_transforms.py`, CPU cases,
  after the eager fix: 147 passed, 0 failed. `test/llm/test_wrapper.py` in the
  bf16 default: 101 passed, 0 failed. `test_llm_objectives.py`,
  `test_llm_envs.py` and `test_llm_collectors.py`: 129 passed, 0 failed.
- Scoring in tokens, text and history modes, padded and packed, with
  `pad_output` True and False, compared against per-row forward passes on the
  branch and on main, under sdpa and eager attention. In bf16, packed against
  padded differs by at most 0.13 under either implementation; sdpa gives the
  same 0.094 with the old boolean mask, so that is bf16 rounding.
- Greedy generation in text, tokens and history modes compared with main. The
  only differences are the new assistant mask on text and tokens output, and
  the first-token log-prob.
- GPU: RTX 3000 Ada laptop (8 GB), vLLM 0.36, torch 2.14, transformers 5.27,
  tensordict 0.16.2.
- GPU-marked tests in `test/llm/test_wrapper.py` and
  `test/llm/test_llm_transforms.py`: 31 passed, 0 failed on the branch, with
  `ray` installed for the sync/async vLLM test. Main has 11 of these tests: 10
  pass and the sync/async test errors on the same missing `ray`. The branch
  adds 20 vLLM mask tests. The vLLM fixtures were shrunk
  to fit 8 GB (`max_model_len` and `max_num_batched_tokens` 4096 instead of
  32768, `gpu_memory_utilization` 0.35 instead of 0.3). At the committed
  values the engine does not start on an 8 GB GPU.
- GPU checks, each on main and the branch: the GRPO `rlhf` loss mask for a
  2-turn vLLM history rollout (Qwen2.5-0.5B-Instruct, with and without
  `with_tokenizer`), first-token log-probs from Transformers generation against
  re-scoring, KL positions for a vLLM batch with different prompt and reply
  lengths (`pad_output` True and False), and packed against padded scoring
  under sdpa, eager and flash_attention_2 in bf16 (at most 0.134 from fp32
  per-row forward passes wherever it runs).
