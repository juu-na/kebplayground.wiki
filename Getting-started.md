This page goes from a laptop with nothing installed to a change of code sent in for review.
It assumes no programming background at all.
The commands are written for Windows, and the ideas behind them are the same on any machine.

Work down the page in order the first time.
After that, [Doing a piece of work](#doing-a-piece-of-work) is the section that comes up every day.

## The words that keep coming up

Reading the rest of this page is much easier once these are clear, and none of them mean anything complicated.

**Repository**, usually shortened to repo, is the project: every file in it plus the record of every change ever made to it.

**GitHub** is the website holding the shared copy of that repository.
The copy on a laptop is a full copy rather than a view of the website, which is why work carries on without an internet connection.

**Git** is the program that moves changes between the two copies and keeps the record of them.
Git and GitHub are separate things with confusingly similar names.

**Terminal** is a window for typing commands rather than clicking buttons.
On Windows the terminal is called PowerShell.

**Command** is one line of text that tells the computer to do one thing, and pressing Enter runs it.
Every grey box on this page holds a command.

**Python** is the language this project is written in.

**Library** is code somebody else wrote that this project uses instead of writing its own.

**Test** is a small piece of code that checks another piece of code does what it is supposed to.
Running the tests is how a change is checked before anyone else sees it.

**Issue** is one task, written up on GitHub, with a description of what needs doing.
Each issue in this project covers one file.

**Branch** is a private line of work, taken so that a half finished change cannot break the copy everyone else is using.

**Commit** is one saved step, with a short note saying what changed.

**Pull request**, usually shortened to PR, is the request to fold a finished branch back in for everyone.
It is where the change gets read and commented on before it counts.

## Opening PowerShell

Press the Windows key, type `powershell`, then press Enter.
A window opens with a line of text and a blinking cursor, waiting for a command.
Windows 11 also has an app called Terminal, which opens the same thing inside a tab.

PowerShell is always sat in one directory, shown at the start of the line, and a command applies to whatever is in that directory.
Being in the wrong directory is behind a good half of all confusing error messages, so it is the first thing to check.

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
Moves into a directory, here one called `kebplayground`.
`cd ..` goes back up one level.

Three habits worth picking up straight away.
Pasting is done with a right click or Ctrl+V, the up arrow brings back the last command instead of retyping it and a path containing a space has to go in quotes, as in `cd "C:\Users\Sam\My Code"`.

## Installing the tools

These commands fetch and install the four things needed.
`winget` is the installer that comes with Windows, so nothing has to be downloaded by hand.
Run them one at a time and accept any prompt that appears.

```powershell
winget install --id Git.Git -e
```
Installs git, the program that records changes and talks to GitHub.

```powershell
winget install --id GitHub.cli -e
```
Installs `gh`, a command that handles signing in to GitHub and opening pull requests without leaving PowerShell.

```powershell
winget install --id astral-sh.uv -e
```
Installs uv, which fetches Python itself and every library this project needs.
Python is not installed separately, since uv brings the exact version the project asks for.

**Close PowerShell and open a new window before carrying on.**
A window only knows about commands that existed when it opened, so `git` or `uv` coming back as "not recognised" nearly always means this step was missed.

On a Mac the same four are installed with `brew install git gh uv`, and the rest of this page is unchanged.

## Signing in to GitHub

```powershell
gh auth login
```
This asks a few questions in the window itself, and the answers are `GitHub.com`, then `HTTPS`, then `Login with a web browser`.
A browser opens to finish the login, so no password is ever typed into PowerShell.
Signing in once covers both `gh` and git.

Every saved change carries a name and an email, which is what appears beside it on GitHub, so git needs to be told what those are.

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Getting the code

```powershell
cd ~\Documents
gh repo clone juu-na/kebplayground
cd kebplayground
```

`~` is shorthand for the personal user directory, so this puts the project in Documents.
Cloning downloads the whole project along with its history, and it is done once and never again.
The last line moves into the project, and every command from here on expects to be run from inside it.

## Setting the project up

```powershell
uv sync
```

This reads the project's list of requirements and creates a directory called `.venv` inside the project, holding the right version of Python along with every library the project uses.

Keeping those in the project rather than installed across the whole machine is deliberate.
Different projects often need different versions of the same library, and separate copies mean installing something for one project cannot quietly break another.

Nothing in `.venv` is written by hand and it is never shared through GitHub, so deleting it costs nothing and `uv sync` builds it again.

## Running the tests and the application

```powershell
uv run python -m unittest discover -s tests -t .
```
Runs every test in the project.
`uv run` in front of a command is what makes it use the project's own Python and libraries, which is why plain `python` is never used here.

Nearly every test fails at the moment, and each failure names a function nobody has written yet.
That is the expected state of the project, and those failures are the to do list.

```powershell
uv run python -m unittest tests.test_pipeline.TestFeatures -v
```
Runs one group of tests instead of all of them, which is the quicker way to work while fixing one thing.
Each issue names the group that belongs to it, and `TestFeatures` above is only an example.
Getting that group to pass is what finishes the issue.

```powershell
uv run python -m kebplayground.cli --mode "study buddy" --algo greedy
```
Runs the application itself.
It stops with `NotImplementedError` until the file behind it is written, which is normal for now.

Should a task call for a library the project does not have yet:

```powershell
uv add requests
```
This fetches it and records it in the project's requirements, and those records are saved along with the code so that everyone else gets the same library.
Instructions found online often say to use `pip install`, which is skipped here, as it installs the library for one laptop only and leaves no record for anyone else.

## Doing a piece of work

The pattern is the same every time.
One issue becomes one branch, that branch becomes one pull request and the pull request gets reviewed and folded in.

### 1. Start from an up to date copy

```powershell
git checkout main
git pull
```
`main` is the name of the shared line of work that everyone builds on.
`git pull` brings down everything merged in since last time.
Skipping this is the most common reason two people's work collides later.

### 2. Make a branch

```powershell
git checkout -b feat/scoring
```
Creates a branch and moves onto it.
Name it after the work being done, starting with `feat/` for something new, `fix/` for a repair, `docs/` for writing and `test/` for tests.
From here, the files can be edited freely, since nothing touches `main` until the branch is merged.

### 3. Check what has changed

```powershell
git status
```
Lists which files have been touched and is the thing to run whenever it is unclear what state the project is in.

```powershell
git diff
```
Shows the exact lines added and removed.
Press `q` to leave that view.

### 4. Save the work as a commit

```powershell
git add .
git commit -m "feat: add weights for each mode"
```
The first line gathers up every change made so far, and the second saves them with a note.

The note follows a set format: a word for the kind of change, a colon, then a short description of what it does.
The words in use here are `feat`, `fix`, `docs`, `test`, `refactor`, `build` and `chore`, and a real example is `fix: stop timetable overlap dividing by zero`.

Committing several times as the work goes along is easier to follow than one enormous commit at the end, so save each time a piece works.

### 5. Send it to GitHub and open a pull request

```powershell
git push -u origin feat/scoring
```
Uploads the branch.
The `-u origin` part is needed the first time a branch is pushed, and `git push` on its own is enough after that.

```powershell
gh pr create --fill
```
Opens the pull request and prints a link to it.
`--fill` fills the title and description in from the commits.
Adding the line `Closes #8` to the description, with the number of the issue being worked on, ties the two together so GitHub closes that issue automatically once the change is merged.

### 6. After the review

Comments on a pull request are answered by making the change, committing and pushing again on the same branch, and the pull request picks the update up on its own.
Once it has been merged the branch has done its job, and the next piece of work starts from a fresh copy:

```powershell
git checkout main
git pull
```

## When something goes wrong

Error messages here are worth reading rather than skipping, since most of them name the problem.

**`git` or `uv` is not recognised as a command.**
PowerShell was opened before the tool finished installing.
Close the window, open a new one and run it again.

**`running scripts is disabled on this system`.**
Windows blocks scripts until told otherwise, and this allows the signed ones:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**`fatal: not a git repository`.**
The command was run somewhere other than the project.
Run `pwd` to see where PowerShell is sat, then `cd` into `kebplayground`.

**`Please tell me who you are`.**
The name and email from the signing in section have not been set yet.

**A push is refused because the branch is behind.**
Somebody else has pushed to the same branch, so their work has to come down first:
```powershell
git pull --rebase
git push
```

**The changes made are not worth keeping.**
This throws away every unsaved change in the project and cannot be undone:
```powershell
git restore .
```

**Something about `.venv` looks broken.**
Delete it and build it again, since nothing in there is written by hand:
```powershell
Remove-Item -Recurse -Force .venv
uv sync
```

**Something else.**
Paste the error message into the group chat.
An error nobody recognises is still a shorter conversation than a description of it.

## Where the rest is written down

- [README](https://github.com/juu-na/kebplayground/blob/main/README.md) covers what the project does and how to run it
- [ARCHITECTURE](https://github.com/juu-na/kebplayground/blob/main/ARCHITECTURE.md) covers what each file is responsible for
- `tests/test_pipeline.py` spells out what every function has to do, and the issues point straight at it
- The issues themselves sit under the Phase 1, Phase 2 and Phase 3 milestones on GitHub
