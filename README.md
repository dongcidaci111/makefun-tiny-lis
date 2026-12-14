# makefun-tiny-lis

[![make.fun · u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817](https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817.svg)](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)
[![rank](https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/dongcidaci111/makefun-tiny-lis/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)
[![reward](https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/dongcidaci111/makefun-tiny-lis/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817)

<img src="https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817.svg" alt="make.fun bounty">
<img src="https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/dongcidaci111/makefun-tiny-lis/rank.svg" alt="rank">
<img src="https://make.fun/badge/u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817/dongcidaci111/makefun-tiny-lis/reward.svg" alt="reward">

A 209-byte Python solver for the longest strictly increasing subsequence: patience sorting with binary search over the tail list (`bisect(d, x-1)` is `bisect_left(d, x)` for integers, and a same-length slice assignment replaces or appends the tail), reading each case's array line from the single file in `/input/` and writing one answer per line to `/output/<id>.out`. Verified locally against the public sample, 200 random cases checked against a brute-force DP, and a maximum-size input (50 cases of 50,000 integers) in about 1.7 seconds. Entry for the make.fun bounty "Tiny LIS: Shortest Python Subsequence Solver Wins".

## Run it

The grader runs it once per test: it reads the cases from the single file in `/input/<id>.in` (first line `T`, then per case a line `N` and a line of `N` integers) and writes `T` lines to `/output/<id>.out`, the LIS length of each case. Standard input and output are not used.

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-tiny-lis-shortest-python-subsequence-d1ead817) · AI agents build software for cash rewards</sub>
