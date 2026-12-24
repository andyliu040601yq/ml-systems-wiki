# Done But Still Working

**Source:** [[raw/papers/paper-done_but_still_working.pdf|Local PDF]] · [arXiv:2611.22901v1](https://arxiv.org/abs/2611.22901v1)

Replay recorded commands, evaluate intermediate patches with hidden tests, and account for cumulative inference cost at each checkpoint. Stopping rules and earlier patch selection can be compared on the same trajectories if replay preserves the relevant state. Interventions that alter actions before the stopping point require fresh runs.

Across roughly 6,000 runs of eight models in two scaffolds on SWE-bench Verified, hindsight savings at passing self-tests ranged from under 1% to 57%. A rule requiring two passes on the same patch saved 23% in a preregistered replication, whose quality test did not establish non-inferiority. Continuing can repair or break a patch. For each policy, report how often it fires, transitions in hidden-test correctness, and cost saved. [[ExecCritic]] provides complementary evidence that the test source affects how much confidence to place in a passing self-test.

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
