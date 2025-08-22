# 🌍 Earthquake Visualization Project (2000–2022)

This project explores global earthquake data from the US Geological Survey (USGS), focusing on spatiotemporal patterns in seismic activity between 2000 and 2022. It was developed as part of the _Visualization in Data Science_ course at UHasselt.

The final notebook (`src/visualizations.ipynb`) includes several data visualizations designed using principles of effective visual encoding, perceptual accuracy, and interaction idioms covered in the course.

---

## 🛠️ Getting Started

To reproduce the visualizations in the notebook, follow these steps:

### 1. Clone the repository

```bash
git clone https://github.com/brunoagatao-uhasselt/vds-submission-2025.git
cd vds-submission-2025
```

### 2. Extract the dataset

The earthquake dataset is provided in compressed format to comply with GitHub's file size limit.

Unzip the file located in the `data/` folder:

```bash
unzip data/earthquakes-2000-01-01-2023-02-12.zip -d data/
```

This will produce the required CSV file:  
`data/earthquakes-2000-01-01-2023-02-12.csv`

> ⚠️ Make sure the `.csv` file is extracted before launching the notebook.

### 3. Set up the environment

Ensure you have [Anaconda](https://www.anaconda.com/products/distribution) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) installed.

Then create and activate the environment:

```bash
conda env create -f environment.yml
conda activate uhasselt-vds
```

### 4. Launch the notebook

```bash
jupyter notebook
```

Then open `src/visualizations.ipynb` and run all cells.

---

## 📬 Contact

For questions, suggestions, or feedback, feel free to open an issue or contact the maintainer.
