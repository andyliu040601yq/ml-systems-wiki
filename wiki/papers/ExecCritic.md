# ExecCritic: Learn to Test, Test to Improve for Coding Agents

**Source:** [[raw/papers/paper-execcritic.pdf|Local PDF]] · [arXiv:2609.09133v1](https://arxiv.org/abs/2609.09133v1)

A test agent writes repository-native behavioral tests independently of the repair agent. A fail-closed qualification step freezes accepted tests. The repair agent uses their execution feedback to revise source code while the tests remain fixed. Separate reinforcement learning objectives train the tester to distinguish good patches from bad ones and the repairer to solve tasks directly or revise after feedback.

On SWE-bench Verified, with the base repairer fixed, the no-test baseline resolves 61.2%. Base-generated tests reduce this to 57.3%, while GPT-5.6-sol-generated tests raise it to 65.3%. Combining the two post-trained Qwen agents reaches 72.6%. The fixed-repairer comparison isolates the effect of changing the test source. The final result combines two trained roles. See [[Verifier-Harness Co-Evolution]] for feedback on tasks without executable tests.

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
