# Flaky Test Report - 2026-12-28

## Summary

- **Flaky tests**: 12
- **Newly flaky** (last 7 days): 12
- **Resolved**: 0
- **Total tests analyzed**: 33361
- **CI runs analyzed**: 60

---

## Flaky Tests

| Test | Failure Rate | Failures | Flaky Score | Last Failed |
|------|--------------|----------|-------------|-------------|
| `.../test_examples.py::test_example[replay-buffer-checkpoint]` 🆕 | 25.0% (6/24) | 6 | 0.50 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[a2c_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[cql_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ta_trainer_config_runs_in_output_dir[ddpg_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[dqn_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[iql_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[ppo_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...rainer_config_runs_in_output_dir[ppo_trainer/config_ewma]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ainer_config_runs_in_output_dir[reinforce_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[sac_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `...ota_trainer_config_runs_in_output_dir[td3_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |
| `..._trainer_config_runs_in_output_dir[tdmpc2_trainer/config]` 🆕 | 5.1% (10/194) | 10 | 0.10 | 2026-12-27 |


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

*Generated at 2026-12-28T06:24:45.618221+00:00*