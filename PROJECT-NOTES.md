# Clean Code, OOP & Pydantic: project notes

_Last updated: 23 Dec 2026_

## Project
**Clean Code, OOP & Pydantic.** Hard-to-read Python is costly to maintain. The goal was to
practise turning "bad example" code into clean code: clear names, small functions, classes,
and validated data models, without changing what the code does.

- **Data:** `data/loans.csv`, a small loans table (30 rows, 9 columns: month, amount, borrower,
  term, interest rate, credit score, income, target).
- **Stack:** Python 3.13, pandas, scikit-learn (for the model-training refactor), Pydantic v2;
  Jupyter notebooks; Docker + Docker Compose; GitHub Actions.

## Approach
1. **Refactor variables** (notebook 01, 7 exercises): intent-revealing and pronounceable names,
   one word per concept, named constants instead of magic numbers, DRY column names,
   no mental mapping, regex named groups as explanatory variables.
2. **Refactor functions** (notebook 02, 9 exercises): one helper that trains and scores three
   scikit-learn models instead of copy-pasted code; one task per function; one level of
   abstraction; no side effects or mutated arguments; default arguments; no boolean flags;
   two or fewer parameters.
3. **Object-oriented programming** (notebook 03, 2 exercises): a first class and object, then a
   `BankAccount` class with deposit/withdraw checks and a subclass that overrides `withdraw`.
4. **Pydantic** (notebook 04, 2 exercises): a constrained model, then a `Person` model
   (name up to 50 characters, age 18–120, email pattern) with a `create_person` function.
5. **CI:** a GitHub Actions workflow runs all four notebooks top to bottom on every push and PR.
6. **Docker:** a Dockerfile (locked dependencies, non-root user) and Compose file with a
   JupyterLab service (localhost only, token from `.env`) and a `check` service that runs every notebook.
7. **Exercise markers closed:** the 18 `# @TODO:` markers in notebooks 01, 02 and 04 were renamed to
   `# Done:` (each exercise was already solved below its marker), so the TODO scanner is clean.
8. **Tests:** the solved Pydantic models and refactored functions are mirrored in an importable
   `exercises/` package (`models.py`, `functions.py`); `tests/` holds pytest unit tests for them plus a
   smoke test that executes all four notebooks with nbclient. `.warden.yml` records the test command:
   `uv run pytest -q` (pytest, nbclient and nbformat are now in the dev group).

## Results
| Check | Result |
|---|---|
| Exercises completed | **20** across 4 notebooks (7 + 9 + 2 + 2) |
| CI "Notebooks" workflow, last run (27 Oct 2026) | **4 / 4 notebooks executed without errors** (GitHub Actions, run log) |
| CI history | 2 runs, both passed |
| Notebooks executed locally with saved outputs (23 Nov 2026, nbconvert `--execute --inplace`, `python3` kernel) | **4 / 4 ran top to bottom, 0 error cells** |
| Automated tests (pytest, 23 Nov 2026) | **18 passed** in about 10 s: 5 notebook smoke tests (4 notebooks + discovery check), 7 Pydantic model tests, 6 function tests |
| Open TODO markers | **0** (18 closed) |
| Notebook 01: refactored loan summary | `Total loan amount for December: 7200`; price helper prints `117.60` after tax and discount |
| Notebook 02: one `train_and_score` helper for 3 models | 23 Nov run: bad example 100.0 / 100.0 / 100.0 %; refactored helper 83.33 / 100.0 / 100.0 % (decision tree / random forest / Gaussian NB). The test split is only 6 of 30 rows and the tree and forest have no `random_state`, so one misclassified row (83.33%) can appear from run to run; this shows the refactor kept behaviour, not model quality |
| Notebook 03: `BankAccount` with fee subclass | $100.00 → $150.00 after a $50 deposit → **$128.50** after a $20 withdrawal + $1.50 fee; overdraft raises `Insufficient funds to cover withdrawal and fee` |
| Notebook 04: Pydantic models | bad input to the constrained model caught as **7 validation errors**; invalid `Person` (name over 50 chars, age under 18, bad email) caught as **3 validation errors**; valid `Person` created |

## Future engineering
- Make the notebooks import from the `exercises/` package instead of repeating the code, so there is one copy; add `BankAccount` (notebook 03) to it with tests.
- Fix `random_state` on the decision tree and random forest in notebook 02 so accuracies are reproducible.
- Add a linter and formatter (ruff) to CI so style rules are checked, not only that cells run.
- Add type checking (mypy or ty) now that the refactored code has type hints.
- Apply the same refactoring steps to a larger, real notebook (done later in the King County project).
- Turn the `Person` and `BannerConfig` Pydantic models into a small FastAPI service (`/people`, `/banner`)
  so the validation rules can be tried over HTTP.
- Read `data/loans.csv` through a Pydantic model (row-level validation report) as a data-quality step.

## Update log
- 19 Oct 2026: repository created from the course template.
- 21 Oct 2026: BankAccount OOP exercise completed.
- 23 Oct 2026: refactoring and Pydantic exercises completed; GitHub Actions notebook CI added.
- 27 Oct 2026: Dockerfile, Docker Compose (JupyterLab + notebook check) and README run guide added.
- 15 Nov 2026: project notes created.
- 15 Nov 2026: executed all 4 notebooks in place (same nbconvert command as CI) so outputs are saved in the repo; results added above.
- 16 Nov 2026: presentation deck added: presentation/clean-code-oop-pydantic.pptx (9 slides).
- 23 Nov 2026: closed all 18 `@TODO` exercise markers (renamed to `Done:`), re-executed the 4 notebooks, added `exercises/` package, pytest suite (18 passed) and `.warden.yml`.
- 22 Dec 2026: changes since the last notes update: Portainer stack: default paths in Docker Desktop form (/run/desktop/mnt/host/c/Projects); Portainer stack: never pull the locally built image (Portainer's re-pull failed with 'pull access denied'); Portainer stack: PROJECTS_DIR defaults to C:/Projects, so the stack deploys without setting it; Add Portainer stack for JupyterLab; +1 more.
- 23 Dec 2026: cleanup — security checks, duplicate code, tornado 6.5.8 -> 6.6.2 and soupsieve 3.0.4 -> 4.1.6 (CVEs), SHA-1 slug marked `usedforsecurity=False`, pytest/nbclient in the dev group with `uv run pytest -q`, pytest job added to CI, README test section.
