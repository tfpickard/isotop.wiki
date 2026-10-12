# Contributing

1. Pick an issue whose **Depends on** items are all merged into `main`.
2. Read [AGENTS.md](https://github.com/tfpickard/isotop/blob/main/AGENTS.md), [docs/VIEW_CONVENTIONS.md](https://github.com/tfpickard/isotop/blob/main/docs/VIEW_CONVENTIONS.md) and the issue in full.
3. Cut the branch named in the issue from an up-to-date `main`. The prefix says what the work is: `feat/`, `fix/`, `refactor/` or `docs/`.
4. Run the gates in the order [AGENTS.md](https://github.com/tfpickard/isotop/blob/main/AGENTS.md#gates) lists.
5. Open a pull request with `Closes #N`. `main` only changes through pull requests.

A change to a golden hash says why in the pull request description and carries the renders. A change that raises a debt counter in `docs/METRICS.md` says why.
