# T4 (10-channel copies; DECISIONS 10 Dec (4))

| model | subset | n (epilepsy / other) | AUC [95% CI] | bal. acc. | sens | spec | threshold |
|---|---|---|---|---|---|---|---|
| spectral_gbm A scratch | nigeria | 219 (127 / 92) | 0.646 [0.569, 0.720] | 0.539 | 0.110 | 0.967 | 0.9324 |
| spectral_gbm A scratch | guinea_bissau | 97 (51 / 46) | 0.588 [0.474, 0.698] | 0.529 | 0.059 | 1.000 | 0.9324 |
| spectral_gbm A scratch | both | 316 (178 / 138) | 0.627 [0.567, 0.688] | 0.537 | 0.096 | 0.978 | 0.9324 |
| shallow A scratch | nigeria | 219 (127 / 92) | 0.641 [0.566, 0.710] | 0.595 | 0.244 | 0.946 | 0.7139 |
| shallow A scratch | guinea_bissau | 97 (51 / 46) | 0.583 [0.468, 0.688] | 0.538 | 0.098 | 0.978 | 0.7139 |
| shallow A scratch | both | 316 (178 / 138) | 0.624 [0.563, 0.684] | 0.579 | 0.202 | 0.957 | 0.7139 |
| hybrid B scratch | nigeria | 219 (127 / 92) | 0.707 [0.638, 0.773] | 0.546 | 0.961 | 0.130 | 0.5089 |
| hybrid B scratch | guinea_bissau | 97 (51 / 46) | 0.629 [0.515, 0.745] | 0.528 | 0.078 | 0.978 | 0.5089 |
| hybrid B scratch | both | 316 (178 / 138) | 0.646 [0.585, 0.706] | 0.560 | 0.708 | 0.413 | 0.5089 |
| labram A pre | nigeria | 219 (127 / 92) | 0.642 [0.565, 0.715] | 0.516 | 0.031 | 1.000 | 0.7499 |
| labram A pre | guinea_bissau | 97 (51 / 46) | 0.474 [0.359, 0.587] | 0.517 | 0.078 | 0.957 | 0.7499 |
| labram A pre | both | 316 (178 / 138) | 0.582 [0.513, 0.643] | 0.515 | 0.045 | 0.986 | 0.7499 |
| labram_ms A pre | nigeria | 219 (127 / 92) | 0.591 [0.512, 0.665] | 0.508 | 0.016 | 1.000 | 0.7907 |
| labram_ms A pre | guinea_bissau | 97 (51 / 46) | 0.477 [0.364, 0.593] | 0.497 | 0.059 | 0.935 | 0.7907 |
| labram_ms A pre | both | 316 (178 / 138) | 0.547 [0.477, 0.611] | 0.503 | 0.028 | 0.978 | 0.7907 |

Study 2 pair (secondary, descriptive, no test): AUC labram_ms - labram

| subset | n | difference [95% CI] |
|---|---|---|
| nigeria | 219 | -0.051 [-0.079, -0.027] |
| guinea_bissau | 97 | 0.003 [-0.033, 0.038] |
| both | 316 | -0.034 [-0.059, -0.011] |
