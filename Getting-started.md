Setting up the project and sending in a change, for people who have not used git or Python before.

Almost everything happens by clicking in VS Code.
Only three things need a typed command, and each one is given in full below.

## 1. Install the tools

Press the Windows key, type `powershell`, press Enter, then paste these in one at a time.
Pasting is a right click.

```powershell
winget install --id Microsoft.VisualStudioCode -e
winget install --id Git.Git -e
winget install --id astral-sh.uv -e
```

VS Code is the app the work happens in.
Git records changes and sends them to GitHub.
uv installs Python and the libraries this project needs, so Python is not installed separately.

Close PowerShell when the three have finished.
Nothing else on this page needs it.

## 2. Get the project onto the laptop

Open VS Code, then:

1. Press Ctrl+Shift+P, which opens a search box at the top
2. Type `git clone`, then pick **Git: Clone**
3. Paste in `https://github.com/juu-na/kebplayground.git` and press Enter
4. Choose a place to put it, such as Documents
5. Sign in to GitHub when the prompt appears, which happens in the browser
6. Choose **Open** when VS Code offers to open the project

The file list on the left is now the project.
This is a one off, and VS Code opens the project again from **File** then **Open Recent**.

## 3. Set it up

Open the terminal inside VS Code with Ctrl+backtick, the key above Tab.
A panel opens at the bottom, and this is the only place commands get typed from now on.

```powershell
uv sync
```

This creates a `.venv` directory holding Python and every library the project uses.
Keeping them inside the project means nothing installed for this one can break anything else on the laptop.
Deleting `.venv` breaks nothing, since `uv sync` builds it again.

## 4. Run the tests

A test is a small piece of code that checks another piece of code does what it should.

```powershell
uv run python -m unittest discover -s tests -t .
```

Nearly everything fails at the moment, and each failure names a function nobody has written yet.
That is the expected state, and those failures are the to do list.

Each issue names one group of tests, and running just that group is quicker:

```powershell
uv run python -m unittest tests.test_pipeline.TestFeatures -v
```

Swap `TestFeatures` for whichever group the issue names.
The issue is finished when that group passes.

`uv run` at the front is what makes the command use the project's own Python, so it belongs in front of every command that runs the code.

## 5. Do a piece of work

Pick an issue from [the issue list](https://github.com/juu-na/kebplayground/issues), then work through the steps below.
All of it happens in VS Code, in the **Source Control** panel on the left, the icon with three joined dots.

### Start on a new branch

A branch is a private copy of the project, so unfinished work cannot break what everyone else is using.

1. Click the branch name in the blue bar at the bottom left, which reads `main` to start with
2. Choose **Create new branch**
3. Name it after the work, such as `feat/scoring`, then press Enter
4. Check the bottom left now shows the new name

Prefixes in use: `feat/` for something new, `fix/` for a repair, `docs/` for writing, `test/` for tests.

### Write the code

Edit the files in the normal way, saving with Ctrl+S.
Changed files turn up in the **Source Control** panel, and clicking one shows the old and new versions side by side.

Run the tests as the work goes along, rather than only at the end.

### Save the work

A commit is one saved step with a note attached, and several small ones are easier to follow than one big one.

1. Open **Source Control**
2. Type a message in the box at the top
3. Click **Commit** and choose **Yes** if VS Code offers to include everything

The message is a word for the kind of change, a colon, then what it does, as in `feat: add weights for each mode`.
The words are the same as the branch prefixes: `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `chore`.

### Send it up and ask for a review

1. Click **Publish Branch** in the same panel, which uploads the work
2. Open the project on GitHub, where a yellow bar now offers **Compare & pull request**
3. Click it, write a line on what changed, add `Closes #8` with the number of the issue, then click **Create pull request**

A pull request is the request to fold the branch into `main`, and it is where the change gets read before it counts.
Adding `Closes #8` closes that issue by itself once the change is merged.

The button in VS Code reads **Sync Changes** after the first publish, and it sends up any further commits, so the pull request keeps itself up to date.

### After the merge

Click the branch name at the bottom left, switch back to `main`, then click **Sync Changes** to bring down everything merged since.
The next piece of work starts from there with a fresh branch.

## When something goes wrong

**`uv` is not recognised as a command.**
The terminal was open before uv finished installing.
Close the terminal panel with the bin icon, open a new one with Ctrl+backtick and try again.

**`running scripts is disabled on this system`.**
Paste this in, then run the command again:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**`fatal: not a git repository`.**
The terminal is somewhere other than the project.
Close VS Code and open the project again through **File** then **Open Recent**.

**Publishing is refused because the branch is behind.**
Click **Sync Changes** first, which brings down the other work, then publish again.

**The changes so far are not worth keeping.**
In **Source Control**, click the arrow beside the changed file to undo it, or the arrow at the top of the list to undo all of them.
This cannot be undone.

**Something about `.venv` looks broken.**
Delete the `.venv` directory in the file list, then run `uv sync` again.

**Anything else.**
Paste the error message into the group chat.
A pasted error is a shorter conversation than a description of one.

## The words that keep coming up

**Repository**, or repo, is the project along with the record of every change made to it.
**GitHub** is the website holding the shared copy, and **git** is the program that moves changes between it and the laptop.
**main** is the shared line of work everyone builds on.
**Branch** is a private line of work, **commit** is one saved step on it and a **pull request** is the request to fold it back into `main`.
**Library** is code somebody else wrote that this project uses.

## Where the rest is written down

- [README](https://github.com/juu-na/kebplayground/blob/main/README.md) covers what the project does and how to run it
- [ARCHITECTURE](https://github.com/juu-na/kebplayground/blob/main/ARCHITECTURE.md) covers what each file is responsible for
- The issues sit under the Phase 1, Phase 2 and Phase 3 milestones, and each one names the file and the tests it covers
