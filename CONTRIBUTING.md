# Contributing to MonWatch-UI

Thanks for your interest in contributing to MonWatch-UI! This project is maintained by [PWARDS-weather](https://github.com/PWARDS-weather) and welcomes contributions from the community — whether you're fixing a bug, improving the UI, or adding new features.

---

## Getting Started

### 1. Fork and Clone

```
git clone https://github.com/YOUR-USERNAME/MonWatch-UI.git
cd MonWatch-UI
```

### 2. Set Up Your Environment

Make sure you have Python 3.10+ installed, then install the package with the
development extras (ruff, pytest, pre-commit):

```
pip install -e ".[dev]"
pre-commit install
```

> **Windows quick start**: `run.bat` still works as before and uses
> `requirements.txt`. The `pyproject.toml` install above is the recommended
> contributor setup on any platform.

### 3. Run the App

```
monwatch              # console script
python -m monwatch    # preferred module entry point (`python -m src` also works)
python Monson.py      # Windows launcher (bare-metal window handling)
```

Or just double-click `run.bat` on Windows.

---

## Code Style

- Keep it readable — this project is also meant to help beginners learn
- Add comments where the logic isn't obvious
- Avoid introducing new dependencies unless necessary — keep the install lightweight

Linting and formatting are enforced with **ruff** (configured in `pyproject.toml`,
pre-commit hook in `.pre-commit-config.yaml`):

```
ruff check path/to/file.py     # lint
ruff format path/to/file.py    # format
```

When you commit, the pre-commit hooks run automatically — ruff fixes lint issues
and the formatting hook normalizes whitespace. Run `pre-commit install` once
after cloning so the hooks are active.

> **Note**: existing code was not mass-formatted when ruff was adopted. Only
> format/modify the code you touch, and keep new code ruff-clean. Line length is
> 120 with double quotes and standard ruff rules plus `E501`, `B008`, `SIM108`
> ignored.

## How to Contribute

### Reporting Bugs

Open an [issue](https://github.com/PWARDS-weather/MonWatch-UI/issues) and include:
- What you expected to happen
- What actually happened
- Steps to reproduce
- Your OS and Python version

### Suggesting Features

Open an issue with the label `enhancement`. Describe the feature and why it would be useful for meteorology or satellite data workflows.

### Submitting a Pull Request

1. Create a new branch from `main`:
   ```
   git checkout -b feature/your-feature-name
   ```
2. Make your changes
3. Test that the app still launches and works correctly
4. Commit with a clear message:
   ```
   git commit -m "Add: brief description of your change"
   ```
5. Push and open a Pull Request against `main`

---

## Code Style

- Keep it readable — this project is also meant to help beginners learn
- Add comments where the logic isn't obvious
- Avoid introducing new dependencies unless necessary — keep the install lightweight

---

## Areas Where Help Is Needed

If you're looking for somewhere to start, these are current priorities:

- [ ] Sea Surface Temperature (SST) layer support
- [ ] Export view as PNG or GeoTIFF
- [ ] Support for GOES and Meteosat satellite data
- [ ] UI stability improvements and error handling
- [ ] Testing and hardening of the Linux/macOS launch path (`run.sh`)
- [ ] Filing/landing shared functionality upstream (Satpy readers/composites, SIFT visualization ideas)

---


---

## License

Contributions to the official repository are accepted under **GPL-3.0-or-later**, the same license as the rest of MonWatch-UI.

## Telling the maintainers (a courtesy, not a license term)

You do **not** need permission, and you do **not** have to email us, before you fork, modify, or redistribute MonWatch-UI under the GPL. Not notifying PWARDS-weather is not a license violation and does not make a GPL-compliant copy unauthorized.

If you want a change included in the official project, open a pull request or write to pwards.sci@gmail.com. Maintainers review official contributions for correctness and safety. That review applies only to what gets merged here. It is not a condition on anyone else's right to use or share the program.

## Unofficial or modified copies

PWARDS-weather is not liable for modified files or builds that were not downloaded from the official GitHub repository:

https://github.com/PWARDS-weather/MonWatch-UI

Copies from anywhere else, including modified files, repacks, and mirrors, might contain malware or be altered for hacking. Damage from those copies is not PWARDS-weather's responsibility.

## Questions?

Open an issue or reach out via the [PWARDS Facebook page](https://www.facebook.com/share/14ShA5G2Wcv/).

Thanks for helping make MonWatch-UI better!
