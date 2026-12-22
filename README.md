# OpenRadioss2PhysicsNeMo

This repository uses [OpenCourant](https://github.com/OpenCourant/OpenCourant) to generate bumper beam crash simulations for the [PhysicsNeMo crash example](https://github.com/NVIDIA/physicsnemo/tree/main/examples/structural_mechanics/crash).

> **Solver update**
> OpenRadioss has been discontinued. OpenCourant is the community continuation of the project. The repository name, notebook filenames, and some script variables still use the original name.

The [Bumper Beam simulation inputs on Hugging Face](https://huggingface.co/datasets/AIRBORNEPANDA/Bumper_Beam_Radioss_Input) include the Starter and Engine files used in this example. Both files are also included in this repository.

Each run varies the shell thickness and the impact position of the rigid pole. [Vortex-Radioss](https://github.com/Vortex-CAE/Vortex-Radioss) converts the resulting OpenCourant ANIM files to the d3plot format that PhysicsNeMo reads.

<p align="center">
<img src="https://github.com/user-attachments/assets/1f0b2f79-35be-4fba-9907-7601a698716e" width="700">

> **Just want the dataset?** The pre-generated training dataset (131 runs) is available on Hugging Face:
> [AIRBORNEPANDA/BumperBeamCrashExample](https://huggingface.co/datasets/AIRBORNEPANDA/BumperBeamCrashExample)

---

## Repository Structure

```
OpenRadioss2PhysicsNeMo/
├── OpenRadioss2PhysicsNeMo_Notebooks/
│   ├── OpenRadioss2PhysicsNeMo_windows.ipynb   # Notebook for Windows
│   └── OpenRadioss2PhysicsNeMo_linux.ipynb     # Notebook for Linux / Google Colab
├── Bumper_Beam_AP_meshed_0000.rad               # OpenCourant Starter file (input deck)
├── Bumper_Beam_AP_meshed_0001.rad               # OpenCourant Engine file (solver settings)
├── radioss_generate_d3plot_dataset.py           # Main simulation script (standalone)
├── generate_global_features_json.py             # Global features JSON extractor (standalone)
├── runradioss.bat                               # Windows run script for OpenCourant
└── requirements.txt                             # Python dependencies
```

---

## Prerequisites

### 1. OpenCourant

Download the archive for your platform from the [OpenCourant releases page](https://github.com/OpenCourant/OpenCourant/releases).

- **Windows x64** — `OpenCourant_win64.zip`
- **Linux x86-64** — `OpenCourant_linux64.zip`

Extract the archive and locate the `OpenCourant/` directory containing `exec/` and `hm_cfg_files/`. Use that directory as the solver path in the scripts.

### 2. Python

Python 3.8 or later.

### 3. Python Dependencies

Install all required packages with:

```bash
pip install -r requirements.txt
```

The main dependencies are:

| Package | Purpose |
|---|---|
| `lasso-python` | d3plot read/write interface used by Vortex-Radioss |
| `tqdm` | Progress bars during batch conversion |
| `psutil` | CPU thread detection |

---

## Installation

Clone this repository:

```bash
git clone https://github.com/HoussemMouradi/OpenRadioss2PhysicsNeMo.git
cd OpenRadioss2PhysicsNeMo
```

Install the Python dependencies and the Vortex-Radioss converter:

```bash
pip install -r requirements.txt
pip install git+https://github.com/Vortex-CAE/Vortex-Radioss.git
```

---

## Usage — Standalone Scripts

The standalone simulation script calls `runradioss.bat` on Windows. For Linux, see the [Linux notebook instructions](#linux--google-colab-notebook).

### Step 1 — Configure and Run Simulations

Open `radioss_generate_d3plot_dataset.py` and adjust the parameters at the bottom of the file under the `if __name__ == "__main__":` block:

```python
nt = 16                          # Number of CPU threads for the solver
openradioss_path = "C:/path/to/OpenCourant"   # Keep the existing variable name
thickness_range = (1.2, 2.0)     # Shell thickness range (mm)
prop_ids_to_change = [2, 7]      # PROP/SHELL IDs to modify
pole_y_range = (-500, 500)       # Rigid pole Y-axis offset range (mm)
number_of_sims = 99              # Number of simulation runs to generate
```

Then run:

```bash
python radioss_generate_d3plot_dataset.py
```

This will create a `RAW_DATA/` directory in the current folder with the following structure:

```
RAW_DATA/
├── Run100/
│   ├── Bumper_Beam_AP_meshed.d3plot
│   ├── Bumper_Beam_AP_meshed_0000.rad   # Modified starter file
│   └── Bumper_Beam_AP_meshed_0001.rad   # Engine file
├── Run101/
│   └── ...
└── ...
```

### Step 2 — Generate the Global Features JSON

Once all simulations are complete, extract the simulation parameters (shell thickness, pole position, initial velocity) from each starter file into a single JSON file used by PhysicsNeMo as global features:

```bash
python generate_global_features_json.py
```

This produces `GLOBAL_FEATURES.json` in the current directory:

```json
{
    "Run100": {
        "velocity_x": -8000.0,
        "rwall_origin_y": 123.45,
        "thickness_scale": 1.73
    },
    "Run101": { ... },
    ...
}
```

---

## Usage — Jupyter Notebooks

The notebooks still reference discontinued OpenRadioss downloads. Use the [OpenCourant archives](#1-opencourant) above and update the extraction and solver paths to point to `OpenCourant/` before running the simulation cells.

> **Warning**
> Run the Linux notebook in a disposable directory. Its Vortex-Radioss setup cell deletes `.git` in the working directory.

### Windows Notebook

**File:** `OpenRadioss2PhysicsNeMo_Notebooks/OpenRadioss2PhysicsNeMo_windows.ipynb`

Designed to run locally on a Windows machine with Jupyter installed.

**Steps covered in the notebook:**
1. Download and extract OpenCourant Windows binaries
2. Install Vortex-Radioss dependencies (`lasso-python`, `tqdm`)
3. Create the `runradioss.bat` run script
4. Download the Bumper Beam input files from Hugging Face
5. Detect CPU threads, define helper functions, and run simulations
6. Generate `GLOBAL_FEATURES.json`

### Linux / Google Colab Notebook

**File:** `OpenRadioss2PhysicsNeMo_Notebooks/OpenRadioss2PhysicsNeMo_linux.ipynb`

Designed for Linux environments and Google Colab. All outputs are saved to local storage (`/content/RAW_DATA/` on Colab).

> 🔗 Open in Google Colab:  <a href="https://colab.research.google.com/gist/HoussemMouradi/6e88c23e0b272621de0aa46c003c027e/openradioss2physicsnemo_linux.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

**Steps covered in the notebook:**
1. Download and extract OpenCourant Linux binaries
2. Install Vortex-Radioss dependencies (`lasso-python`, `tqdm`)
3. Create the `runradioss.sh` run script
4. Download the Bumper Beam input files from Hugging Face
5. Detect CPU threads, define helper functions, and run simulations
6. *(Colab only)* Compress `RAW_DATA/` into a zip archive and download it
7. Generate `GLOBAL_FEATURES.json`

---

## How It Works

Each simulation run samples random values for two parameters within the configured ranges:

- **Shell thickness** — applied uniformly to all `PROP/SHELL` IDs listed in `prop_ids_to_change`
- **Pole Y-axis offset** — shifts the rigid pole impact position along the beam

For each run, the pipeline:
1. Writes a modified copy of the master starter file (`_0000.rad`) with the new parameters
2. Copies the engine file (`_0001.rad`) unchanged
3. Runs the OpenCourant Starter (pre-processor) then Engine (solver)
4. Converts the ANIM output to d3plot format using Vortex-Radioss

---

## Related Links

| Resource | Link |
|---|---|
| PhysicsNeMo crash example | [github.com/NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo/tree/main/examples/structural_mechanics/crash) |
| OpenCourant | [github.com/OpenCourant/OpenCourant](https://github.com/OpenCourant/OpenCourant) |
| Vortex-Radioss | [github.com/Vortex-CAE/Vortex-Radioss](https://github.com/Vortex-CAE/Vortex-Radioss) |
| Pre-generated dataset (Hugging Face) | [AIRBORNEPANDA/BumperBeamCrashExample](https://huggingface.co/datasets/AIRBORNEPANDA/BumperBeamCrashExample) |
| Bumper Beam input files (Hugging Face) | [AIRBORNEPANDA/Bumper_Beam_Radioss_Input](https://huggingface.co/datasets/AIRBORNEPANDA/Bumper_Beam_Radioss_Input) |

