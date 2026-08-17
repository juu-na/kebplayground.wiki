Everything needed to get this project running on Windows, written for someone who has not used a terminal, Python or git before.
Work down the page in order the first time.
After that, the [Daily workflow](#daily-workflow) section is the part that gets used every day.

## PowerShell

PowerShell is the app where commands are typed instead of clicked.
A command is one line of text, and pressing Enter runs it.
Every code block on this page is a command meant to be typed into PowerShell.

To open it, press the Windows key, type `powershell`, then press Enter.
Windows 11 comes with an app called Terminal, which opens PowerShell inside a tab, and that works just as well.

PowerShell always sits in one directory at a time, shown at the start of the line, and a command runs against that directory.
Three commands cover almost all of it:

```powershell
pwd
```
Prints the directory currently sat in.

```powershell
ls
```
Lists what is in that directory.

```powershell
cd kebplayground
```
Moves into a directory, in this case one called `kebplayground`.
`cd ..` goes back up one level.

Two things that save trouble later.
Pasting into PowerShell is done with a right click or Ctrl+V, and pressing the up arrow brings back the last command instead of retyping it.
A path with a space in it goes in quotes, as in `cd "C:\Users\Sam\My Code"`.

## One time setup

### Install the tools

`winget` is the installer built into Windows, so these three lines fetch and install everything needed.
Run them one at a time and accept any prompt that appears.

```powershell
winget install --id Git.Git -e
```
Git tracks the history of the code and is what talks to GitHub.

```powershell
winget install --id GitHub.cli -e
```
The `gh` command, used here to log in to GitHub and to open pull requests.

```powershell
winget install --id astral-sh.uv -e
```
uv installs Python itself and every library this project uses.
Python does not need installing separately, as uv fetches the version the project asks for.

**Close PowerShell and open it again after installing.**
New commands are only found in a window opened after the install finished, so `git` or `uv` reading as "not recognised" almost always means this step was skipped.

### Sign in to GitHub

```powershell
gh auth login
```
Answer `GitHub.com`, then `HTTPS`, then `Login with a web browser` and follow what appears on screen.
This one login covers both `gh` and `git`, so a password is never typed into PowerShell itself.

Git also stamps a name and an email on every commit, which is what shows up next to the change on GitHub.

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Get the code

```powershell
cd ~\Documents
gh repo clone juu-na/kebplayground
cd kebplayground
```
`~` is shorthand for the user directory, so the project lands in Documents.
Cloning copies the whole project down along with its history, and only needs doing once.
Every command further down this page expects to be run from inside the `kebplayground` directory.

### Install the project

```powershell
uv sync
```
Reads `pyproject.toml`, works out which Python version and which libraries the project needs and puts them in a `.venv` directory inside the project.

That directory is the point of the whole exercise.
Libraries live per project rather than being installed once for the whole machine, so two projects wanting different versions of the same library cannot break each other.
`.venv` is never committed, and `uv sync` rebuilds it at any time, so deleting it is safe.

## Running things

```powershell
uv run python -m unittest discover -s tests -t .
```
Runs the tests.
`uv run` is what puts the project's own libraries in front of the command, so plain `python` on its own is not used here.

Nearly every test fails at the moment, each one naming a function that has not been written yet.
That is the intended state, and the failures are the checklist.

```powershell
uv run python -m unittest tests.test_pipeline.TestFeatures -v
```
Runs one test class rather than all of them, which is what makes a single ticket quick to work on.
Each issue names the class that belongs to it.

```powershell
uv run python -m kebplayground.cli --mode "study buddy" --algo greedy
```
Runs the application.
This raises `NotImplementedError` until `cli.py` is written.

Adding a library, should a ticket call for one:

```powershell
uv add requests
```
Fetches it, records it in `pyproject.toml` and updates `uv.lock`, and both of those files are committed.
`pip install` is not used on this project, since it puts the library outside the record and nobody else gets it.

## Daily workflow

Work happens on a branch, which is a separate line of history, so `main` keeps working while a change is half finished.
One issue means one branch, which becomes one pull request.

### 1. Start from an up to date main

```powershell
git checkout main
git pull
```
`git pull` brings down what everyone else has merged since last time.
Skipping this is the usual cause of a conflict later on.

### 2. Make a branch

```powershell
git checkout -b feat/scoring
```
Creates the branch and moves onto it in one go.
Name it after the work, with a prefix matching the kind of change: `feat/` for a new feature, `fix/` for a bug, `docs/` for documentation, `test/` for tests.

### 3. Write the code and check where things stand

```powershell
git status
```
Lists which files have been changed, and is worth running whenever it is unclear what state things are in.

```powershell
git diff
```
Shows the actual lines that changed.
Press `q` to get out of it.

### 4. Commit

A commit is one saved step in the history, with a message saying what it did.

```powershell
git add .
git commit -m "feat: add weights for each mode"
```
`git add .` stages every change made so far and `git commit` saves them.

Messages follow the conventional commit format, which is a type, a colon, then a short description in the present tense.
The types in use here are `feat`, `fix`, `docs`, `test`, `refactor`, `build` and `chore`.
Keep the description brief, as in `fix: stop timetable overlap dividing by zero`.

Several small commits are easier to follow than one that changes everything, so commit each time a piece works.

### 5. Push and open a pull request

```powershell
git push -u origin feat/scoring
```
Sends the branch to GitHub.
The `-u origin` part is only needed the first time a branch is pushed, and `git push` on its own does it after that.

```powershell
gh pr create --fill
```
Opens the pull request, which is the request for the change to be reviewed and merged into `main`.
`--fill` takes the title and description from the commits.
Mention the issue it belongs to in the description, writing `Closes #8`, and GitHub closes that issue when the pull request merges.

### 6. After review

Review comments are dealt with by committing again on the same branch and pushing, and the pull request updates itself.
Once it is merged, the branch is finished with:

```powershell
git checkout main
git pull
```

## When something goes wrong

**`git` or `uv` is not recognised as a command.**
PowerShell was opened before the install finished.
Close the window, open a new one and try again.

**`running scripts is disabled on this system`.**
Windows blocks scripts by default, and this allows the ones signed for the current user:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**`fatal: not a git repository`.**
The command was run outside the project.
`cd` into `kebplayground` and check with `pwd`.

**`Please tell me who you are`.**
The name and email from the setup section have not been set.

**A push is rejected because the branch is behind.**
Someone else has pushed to the same branch.
```powershell
git pull --rebase
git push
```

**Something is broken and the changes are not worth keeping.**
This throws away every uncommitted change, so it cannot be undone:
```powershell
git restore .
```

**The `.venv` directory looks wrong.**
Delete it and run `uv sync` again, since nothing in it is written by hand.
```powershell
Remove-Item -Recurse -Force .venv
uv sync
```

## Where things are written down

- [README](https://github.com/juu-na/kebplayground/blob/main/README.md) covers what the project does and how to set it up and run it
- [ARCHITECTURE](https://github.com/juu-na/kebplayground/blob/main/ARCHITECTURE.md) covers what each module is responsible for
- `tests/test_pipeline.py` states what every function has to do and is the checklist the issues point at
- The issues themselves are grouped under the Phase 1, Phase 2 and Phase 3 milestones
