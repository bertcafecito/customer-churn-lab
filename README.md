# customer-churn-lab

## Business problem

A fictional SaaS company wants to rank subscribers who are active at the end of each month by how likely they are to cancel the following calendar month. The company can contact only 10% of eligible customers. I model the risk of cancellation. I don't estimate how incentives affect that risk.

The dataset covers January through December 2025 and includes 41,907 labeled snapshots through November. For the 2,960 eligible customers in December, January 2026 outcomes are unknown. I use no personal data. Because the data is simulated, the results may not generalize to real customers.

I train the model on snapshots from January through August, validate it on September data, and report final test results for November. The source README suggests holding out both October and November for testing. I leave October out of the split so that September's outcomes are known before the November snapshot. I exclude IDs, snapshot dates, cancellation dates, and outcomes from the model's input features.

## Getting Started

### Using a virtual environment (recommended)

**TL;DR** I recommend using a Python virtual environment on all platforms. Install the packages in `requirements.txt`, then launch Jupyter from the repository root.

A virtual environment keeps this lab's dependencies separate from your system Python installation and other projects. You can install packages with pip without administrator privileges.

From the repository root, create and activate a virtual environment using the commands for your platform.

**Windows (PowerShell)**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> **Windows troubleshooting**
>
> If PowerShell says “running scripts is disabled on this system,” run the following commands in the same terminal. The policy change lasts only until you close that PowerShell session.
>
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
> .\.venv\Scripts\Activate.ps1
> ```

**macOS and Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Install dependencies and launch Jupyter

With the environment active, run these commands on any platform.

```sh
python -m pip install -r requirements.txt
python -m notebook
```

> **Windows Smart App Control**
>
> If you see “Smart App Control has blocked part of this app” when running `jupyter notebook`, use `python -m notebook` as shown above. This launches Notebook through Python and lets you keep Smart App Control enabled.
>
> If you haven't activated the virtual environment, run this from the repository root in PowerShell.
>
> ```powershell
> .\.venv\Scripts\python.exe -m notebook
> ```

In the Jupyter file browser, open the `notebooks/` folder to create or open a notebook.

When you return to the lab in a new terminal, run the activation command for your platform and then launch Jupyter again.

## Development Guidelines

### Commit Message Convention

This project follows the [Conventional Commits](https://www.conventionalcommits.org/) specification to maintain a consistent and meaningful commit history.

#### Format

```
<type>(<scope>): <description>
```

The scope is optional but recommended when changes affect a specific component or module.

#### Commit Types

| Type | Description |
| --- | --- |
| `feat` | Introduce a new feature |
| `fix` | Fix a bug |
| `docs` | Update documentation |
| `style` | Apply code formatting changes |
| `refactor` | Restructure existing code |
| `perf` | Improve performance |
| `test` | Add or update tests |
| `build` | Modify build systems or dependencies |
| `ci` | Modify CI/CD configurations |
| `chore` | Perform general maintenance |
| `revert` | Revert a previous commit |

#### Examples

```
feat(api): add customer endpoint
fix(parser): handle invalid dates
docs: update installation instructions
test: add unit tests for event processing
ci: configure GitHub Actions
build: add devcontainer configuration
chore(deps): update dependencies
```

#### Breaking Changes

To indicate a breaking change, add `!` after the commit type or scope
or include a `BREAKING CHANGE:` footer.

```
feat(api)!: update response schema
```

#### Best Practices

- Use imperative verbs such as add, fix, or update.
- Use lowercase commit descriptions.
- Keep commit subjects under 72 characters where practical.
- Keep each commit focused on a single logical change.
- Include a commit body when additional context is needed.
- Clearly identify breaking changes.
- Never commit secrets or credentials.
