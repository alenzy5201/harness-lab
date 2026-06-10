# harness-lab

This repository composes the harness main repository and the experiment
workspace with Git submodules.

## Layout

- `agents_master/`: main harness repository.
- `harnessv3/`: experiment repository.

`harnessv3/.claude/agents`, `harnessv3/.claude/commands`, and
`harnessv3/.claude/harness-scripts` are relative symlinks to `agents_master/`,
so the experiment workspace can consume the current main harness content inside
this parent checkout.

## Clone

```bash
git clone --recurse-submodules https://github.com/alenzy5201/harness-lab.git
```

For an existing checkout:

```bash
git submodule update --init --recursive
```

## Update Submodules

Commit and push changes inside a submodule first. Then commit the updated
submodule pointer in this parent repository:

```bash
cd agents_master
git commit -am "..."
git push
cd ..
git add agents_master
git commit -m "chore: update agents_master submodule"
git push
```
