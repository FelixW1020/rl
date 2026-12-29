# Flaky Test Report - 2026-12-29

## Summary

- **Flaky tests**: 12
- **Newly flaky** (last 7 days): 12
- **Resolved**: 0
- **Total tests analyzed**: 33365
- **CI runs analyzed**: 60

---

## Flaky Tests

| Test | Failure Rate | Failures | Flaky Score | Last Failed |
|------|--------------|----------|-------------|-------------|
| `.../test_examples.py::test_example[replay-buffer-checkpoint]` 🆕 | 64.7% (11/17) | 11 | 0.71 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[a2c_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[cql_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ta_trainer_config_runs_in_output_dir[ddpg_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[dqn_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[iql_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[ppo_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...rainer_config_runs_in_output_dir[ppo_trainer/config_ewma]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ainer_config_runs_in_output_dir[reinforce_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[sac_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `...ota_trainer_config_runs_in_output_dir[td3_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |
| `..._trainer_config_runs_in_output_dir[tdmpc2_trainer/config]` 🆕 | 5.5% (10/182) | 10 | 0.11 | 2026-12-28 |


### Newly Flaky Tests

- `.github/unittest/examples/scripts/test_examples.py::test_example[replay-buffer-checkpoint]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[a2c_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[cql_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[ddpg_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[dqn_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[iql_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[ppo_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[ppo_trainer/config_ewma]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[reinforce_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[sac_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[td3_trainer/config]`
- `test/test_configs.py::test_sota_trainer_config_runs_in_output_dir[tdmpc2_trainer/config]`

---

## Configuration

- Minimum failure rate: 5%
- Maximum failure rate: 95%
- Minimum failures required: 2
- Minimum executions required: 3

---

*Generated at 2026-12-29T06:16:48.695445+00:00*