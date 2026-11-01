
Can a cat's home, care and background predict which of four behaviour problems it has: litterbox issues, excessive grooming, aggression towards humans and fearfulness? Each is a separate yes/no answer, so a cat can have several at once.

## Data

University of Helsinki feline survey, CC BY 4.0, both files in `data/`:

1. Mikkola, S., Salonen, M., Hakanen, E. and Lohi, H. (2022) *Feline environmental variables data*. Figshare. https://doi.org/10.6084/m9.figshare.21118915
2. Mikkola, S., Salonen, M., Hakanen, E., Sulkama, S. and Lohi, H. (2022) *Feline behavior and personality survey data (Version 2)*. Figshare. https://doi.org/10.6084/m9.figshare.14899077.v2

## Folder structure

1. `data/` the two Excel files
2. `notebooks/` the numbered notebooks
3. `src/` and `reports/` for later milestones
4. `requirements.txt` and `.gitignore`

## Setup

Python 3.14.8.

    git clone https://github.com/Natalia-Kowalska/ct4101-ml-project.git
    cd ct4101-ml-project
    python -m venv .venv
    source .venv/Scripts/activate
    pip install -r requirements.txt
    jupyter lab

On Windows PowerShell the activation line is `.venv\Scripts\Activate.ps1`.

## How to run

Open each notebook and use **Kernel, then Restart Kernel and Run All Cells**, in this order:

1. `01_data_audit.ipynb` the data audit
2. `02_labels_and_baseline.ipynb` labels, split, preprocessing pipeline and baselines

## Repository

https://github.com/Natalia-Kowalska/ct4101-ml-project
