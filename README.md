# Neural Networks for Image Classification – CIFAR-10

## Repository Structure

```text
AI_and_ML-Coursework-Assessment-01/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── .venv/                         # Local virtual environment (not committed)
│
├── data/
│   ├── cifar-10-batches-py/       # Downloaded CIFAR-10 dataset
│   └── cifar-10-python.tar.gz
│
├── notebooks/
│   ├── Exercise_01_CIFAR10_MLP.ipynb
│   ├── Exercise_02_CNN.ipynb
│   ├── Exercise_03.ipynb
│   ├── Exercise_04_widthDepth_experiments.ipynb
│   │
│   ├── data/                      # Notebook-generated data, if applicable
│   ├── outputs/                   # Notebook-level experimental outputs
│   ├── .outputs/                  # Additional experimental results
│   │
│   └── mlp_training_validation_accuracy.png
│
├── outputs/
│   ├── mlp_1/
│   ├── cnn_2/
│   ├── cnn_4/
│   └── exercise_03/
│
└── src/
    └── utils.py
```

### Directory Description

| Directory/File | Purpose |
|---|---|
| `notebooks/` | Contains the four exercise implementations and experiments. |
| `data/` | Stores the downloaded CIFAR-10 dataset. |
| `outputs/` | Stores generated experimental results and visualisations. |
| `src/` | Contains reusable Python utility functions. |
| `requirements.txt` | Lists the Python dependencies required to run the project. |
| `.gitignore` | Excludes virtual environments, datasets, and other generated or unnecessary files from Git tracking. |

**Note:** The `.venv/` directory and downloaded datasets are not included in the GitHub repository. Each group member must create their own virtual environment and download the dataset locally.

---

## Technologies and Dependencies

The project uses the following technologies:

- **Python 3.12** – Primary programming language.
- **PyTorch** – Neural network implementation and model training.
- **Torchvision** – CIFAR-10 dataset loading and image transformations.
- **NumPy** – Numerical operations.
- **Pandas** – Experimental result organisation and analysis.
- **Matplotlib** – Training curves and experimental visualisations.
- **Seaborn** – Statistical visualisations.
- **Scikit-learn** – Evaluation and machine learning utilities.
- **Pillow (PIL)** – Image processing.
- **Jupyter** – Notebook execution support.
- **Visual Studio Code** – Development environment.

---

## Installation and Environment Setup

The project is developed and executed using **Visual Studio Code (VS Code)** on Windows.

Follow the instructions below to configure the development environment.

### 1. Install Python 3.12

Ensure Python 3.12 is installed.

Verify the installation using the VS Code terminal or Windows PowerShell:

```powershell
py -3.12 --version
```

### 2. Clone the Repository

Clone the GitHub repository:

```powershell
git clone <REPOSITORY_URL>
```

Navigate to the project directory:

```powershell
cd AI_and_ML-Coursework-Assessment-01
```

Replace `<REPOSITORY_URL>` with the actual GitHub repository URL.

### 3. Open the Project in VS Code

Open Visual Studio Code.

Select **File → Open Folder** and navigate to the cloned project directory.

Alternatively, open the project directly from the terminal:

```powershell
code .
```

### 4. Install the Required VS Code Extensions

Open the Extensions panel in VS Code (`Ctrl + Shift + X`) and install:

- **Python** – Microsoft
- **Jupyter** – Microsoft

These extensions provide Python interpreter selection and Jupyter Notebook execution within VS Code.

### 5. Create a Virtual Environment

Open the integrated VS Code terminal using:

`Ctrl + ``

Create a virtual environment using Python 3.12:

```powershell
py -3.12 -m venv .venv
```

### 6. Activate the Virtual Environment

Activate the environment through the VS Code terminal:

```powershell
.venv\Scripts\Activate.ps1
```

### 7. Upgrade pip

```powershell
python -m pip install --upgrade pip
```

### 8. Install Dependencies

Install all required packages using the shared requirements file:

```powershell
python -m pip install -r requirements.txt
```

### 9. Register the Jupyter Kernel

Register the environment as a Jupyter kernel:

```powershell
python -m ipykernel install --user --name nn-project --display-name "Python (Neural Networks)"
```

This allows the environment to be selected when executing notebooks in VS Code.

### 10. Verify the Installation

Run the following command in the VS Code terminal to verify the required libraries:

```powershell
python -c "import torch, torchvision, numpy, pandas, matplotlib, seaborn, sklearn, PIL, jupyter, ipykernel; print('All dependencies installed successfully!')"
```

---

## Running the Exercise Notebooks in VS Code

After completing the environment setup, follow these steps to execute the coursework notebooks.

### 1. Open the Project

Open the cloned project folder in Visual Studio Code.

Ensure the project root directory is open rather than opening individual notebooks separately.

### 2. Select the Python Interpreter

1. Open the Command Palette using `Ctrl + Shift + P`.
2. Search for **Python: Select Interpreter**.
3. Select the Python interpreter associated with the project's `.venv` environment.

The selected interpreter should point to:

```text
.venv\Scripts\python.exe
```

### 3. Open the Required Notebook

Navigate to the `notebooks/` directory in the VS Code Explorer.

Open the required `.ipynb` file.

### 4. Select the Jupyter Kernel

Select the kernel from the top-right corner of the notebook interface.

Choose:

**Python (Neural Networks)**

Alternatively, select the Python interpreter associated with `.venv`.

Ensure that the selected kernel uses the project's virtual environment.

### 5. Execute the Notebook

Execute the notebook cells in their intended order using the notebook interface.

You can:

- Run individual cells using the cell execution controls.
- Run all cells using **Run All**.
- Restart the kernel and execute all cells using **Restart Kernel and Run All**.

Allow each cell to finish executing before proceeding when subsequent cells depend on its output.

### Notebook Execution Order

The notebooks should be executed in the following order to follow the coursework structure.

| Exercise | Notebook | Description |
|---|---|---|
| Exercise 1 | `Exercise_01_CIFAR10_MLP.ipynb` | Implementation and evaluation of the MLP classifier. |
| Exercise 2 | `Exercise_02_CNN.ipynb` | Implementation and evaluation of the CNN classifier. |
| Exercise 3 | `Exercise_03.ipynb` | Investigation of dropout and data augmentation. |
| Exercise 4 | `Exercise_04_widthDepth_experiments.ipynb` | Investigation of network width and depth. |

**Important:** Exercise 3 uses the CNN developed in Exercise 2 as its baseline. Exercise 4 independently investigates CNN architectural complexity.

The CIFAR-10 dataset is downloaded through the torchvision dataset loader when required. Generated experimental results and visualisations are saved in the corresponding output directories.

---

## Results and Output Files

Experimental outputs are organised into directories according to the corresponding coursework exercise.

| Output Directory | Description |
|---|---|
| `outputs/mlp_1/` | MLP experimental results. |
| `outputs/cnn_2/` | CNN experimental results. |
| `outputs/exercise_03/` | Dropout and data augmentation experimental results. |
| `outputs/cnn_4/` | CNN width and depth experimental results. |

The generated outputs may include:

- Training and validation loss plots.
- Accuracy curves.
- Comparative performance tables.
- Model parameter counts.
- Experimental result files.
- Additional visualisations supporting the analysis.

The notebooks also contain the corresponding experimental implementations and analysis.

---

## Reproducibility

To support reproducibility and fair experimental comparisons, the following practices are maintained:

1. A fixed random seed of **42** is used for the relevant experiments.
2. The original CIFAR-10 training and test partitions are preserved.
3. A consistent 45,000/5,000 training-validation split is used across the experiments.
4. The original 10,000-image test partition remains separate from training and validation.
5. Comparable training conditions are maintained when evaluating different architectures and regularisation techniques.
6. Experimental results and visualisations are saved in organised output directories.
7. Python dependencies are documented in `requirements.txt`.

### Hardware Considerations

The experiments use PyTorch and automatically select an available CUDA-enabled GPU when supported. Otherwise, training runs using the CPU.

Execution time may vary depending on the available hardware.

For consistent results, use the same dataset partitions, random seed, preprocessing procedures, and training configurations when reproducing the experiments.