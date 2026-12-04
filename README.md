# Connect Four: Adversarial Search with Minimax and Alpha-Beta Pruning

A Jupyter Notebook project that implements the game Connect Four and a depth-limited **Minimax** search with **Alpha-Beta pruning**.

Connect Four is used because its state space (about 4.5 trillion positions) is far too large for exhaustive minimax. The search must stop at a depth limit and score non-terminal positions with a heuristic, and alpha-beta pruning makes that search much faster without changing the result.

## What the notebook contains

1. **Environment:** a 6x7 board with gravity (pieces fall to the lowest empty row).
2. **State description:** the board is a 6x7 NumPy array (`0` empty, `1` Red/Maximizer, `-1` Yellow/Minimizer), with the formal game functions `PLAYER`, `ACTIONS`, `RESULT`, `TERMINAL` and `UTILITY`.
3. **Heuristic evaluation function:** scores every window of four cells from Red's perspective and gives a bonus for the centre column.
4. **Human vs Human:** an interactive board where you click a column to drop a piece.
5. **Depth-limited Minimax with Alpha-Beta pruning:** the pruning logic is implemented in the `minimax` function, with centre-first column ordering to prune more branches.

## Results

Searching from the empty board at depth 5:

| Search | Best column | Score | Nodes visited |
|---|---|---|---|
| Minimax with Alpha-Beta | 3 (centre) | 12 | 641 |

## Repository structure

```
.
├── connect4_alphabeta.ipynb   # main notebook
├── environment.yml            # conda environment
└── README.md                  # this file
```

## Installation

These steps are for Windows using Miniconda. On macOS or Linux, steps 2 to 6 are the same in a normal terminal.

### 1. Install Miniconda

Download the **Windows 64-bit (x86_64) graphical installer** from https://www.anaconda.com/docs/getting-started/miniconda/install and run it. Choose **Just Me**, leave **Add to PATH** unticked, and finish the install.

### 2. Open Anaconda Prompt

Press the Windows key, type **Anaconda Prompt**, and open it. Check the install:

```
conda --version
```

### 3. Accept the channel Terms of Service (first install only)

If conda reports a Terms of Service error, run:

```
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
```

### 4. Get the project

```
git clone <repository-url>
cd <repository-folder>
```

Replace `<repository-url>` and `<repository-folder>` with this repository's URL and folder name. If you downloaded a ZIP instead, extract it and `cd` into the extracted folder (use `cd /d` if it is on another drive).

### 5. Create the environment

```
conda env create -f environment.yml
```

This creates an environment named `myproject` with Python 3.11, Jupyter Notebook, NumPy, pandas, Matplotlib and ipympl.

### 6. Activate the environment and start Jupyter

```
conda activate myproject
jupyter notebook
```

## Running the notebook

1. In the Jupyter file list, open `connect4_alphabeta.ipynb`.
2. Check that the kernel in the top right says **Python 3 (ipykernel)**.
3. Choose **Kernel > Restart Kernel and Run All Cells**.

The notebook runs from top to bottom without errors. In the Human vs Human step, click inside a column of the board to drop a piece. Red moves first.

## Troubleshooting

- **The board shows only the text "Figure":** the interactive widget did not load. Stop Jupyter with `Ctrl + C`, start it again with `jupyter notebook` from inside the activated environment, then restart the kernel and run all cells.
- **`conda` is not recognized:** use **Anaconda Prompt**, not Command Prompt or PowerShell.
- **The environment already exists:** update it instead with `conda env update -n myproject -f environment.yml --prune`.

## Author

Ujwal
