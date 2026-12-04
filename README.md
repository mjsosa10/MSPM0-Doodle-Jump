# MSPM0 Doodle Jump

Doodle Jump for the TI LP-MSPM0G3507 LaunchPad. This repository contains the game and its Code Composer Studio (CCS) project. The ECE 319K course repository checks out the game as the `ECE319K_Lab9` submodule.

## Open and build the game

Import `ECE319K_Lab9` into CCS when working from the course checkout. From a standalone clone, import the repository root. The project was tested with CCS 20.4.0, TI Arm Clang 4.0.4 LTS, and MSPM0 SDK 1.10.01.05.

## Make and publish a game change

In PowerShell, replace the example path with your local `MSPM0_ValvanoWare` folder. Create a branch before editing because the course submodule starts at a pinned commit.

```powershell
$course = 'C:\path\to\MSPM0_ValvanoWare'
$game = Join-Path $course 'ECE319K_Lab9'
git -C $game fetch origin
git -C $game switch -c game/my-change origin/main
```

Edit the game in `ECE319K_Lab9`, then build and test it in CCS. Stage the files you changed. The command below uses `Lab9Main.c` as an example.

```powershell
git -C $game add -- Lab9Main.c
git -C $game commit -m "Describe the game change"
git -C $game push -u origin game/my-change
```

Open a pull request in this game repository and merge it into `main` after testing.

## Update the course submodule

After the game pull request is merged, use a clean game working tree to check out the merged game commit. In the course repository, review the submodule change and commit only the pointer. The example assumes the course checkout is on `main`.

```powershell
git -C $game fetch origin
git -C $game switch --detach origin/main

git -C $course diff --submodule=log -- ECE319K_Lab9
git -C $course commit --only -m "Update Lab 9 game version" -- ECE319K_Lab9
git -C $course push origin main
```

The game push publishes the source changes. The course push records which game commit to check out. The `--only` option leaves other local course changes out of the commit.
