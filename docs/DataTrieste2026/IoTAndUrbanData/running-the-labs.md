# Running the workshop labs on your own computer or on Google Colab

Advanced Workshop on IoT and Urban Data, Day 1 and Day 2. Written 2026-11-19 for the student packages `v1.0.2-colab`.

The course JupyterLab was for participants during the school, so use one of the two options below.

You need the lab package for the day:

| Day | Package |
|---|---|
| Day 1 (Ghana IoT sensor) | [CODATA26_Day1_Student_v1.0.2-colab.zip](Day1/CODATA26_Day1_Student_v1.0.2-colab.zip) |
| Day 2 (urban data, synthetic tile) | [CODATA26_Day2_Student_v1.0.2-colab.zip](Day2/CODATA26_Day2_Student_v1.0.2-colab.zip) |

The Day 2 package also contains all of Day 1. If you work on your own computer, you can download only the Day 2 package and use it for both days.

## Option 1: your own computer, with conda

About 15 minutes the first time. You need about 2 GB of free disk space and a good network connection (the environment downloads several hundred megabytes). You already have conda (Miniforge) and the `sords` folder on your Desktop from the ANN session.

### 1. Open a terminal

The same as in the ANN session: on Windows **PowerShell** (Start menu, type PowerShell), on macOS **Terminal**.

Check that conda works:

```
conda --version
```

### 2. Unzip the package into your sords folder

Download the package and unzip it into the `sords` folder on your Desktop. You get a folder such as `sords/CODATA26_Day2_Student_v1.0.2-colab`.

In the terminal, go into that folder (Windows and macOS):

```
cd ~/Desktop/sords/CODATA26_Day2_Student_v1.0.2-colab
```

Use the Day 1 folder name instead if you downloaded the Day 1 package.

### 3. Create the environment (once)

From inside the package folder:

```
conda env create -f environment/environment.yml
```

This creates an environment called `codata26` with Python 3.12, pandas, scikit-learn, the geospatial libraries (geopandas, rasterio, pyproj, shapely), JupyterLab, and the course helper library from the package. It takes a few minutes.

You only do this once, even if you use both packages. If it stops with "prefix already exists", the environment is already there: go to step 4.

### 4. Start JupyterLab (every time)

From inside the package folder:

```
conda run --no-capture-output -n codata26 jupyter lab
```

JupyterLab opens in your browser. If it does not, copy the link that starts with `http://127.0.0.1:8888/lab?token=` from the terminal into your browser.

In the file panel on the left, open `notebooks/participant/D0_login_selftest.ipynb` and choose *Run → Run All Cells*. It must print **READY ✓**.

Then open the lab notebooks from the same folder (`notebooks/participant/`). Always open them from there: the notebooks find the data and the helper library relative to that folder. Your work is saved in the package's `outputs/` folder, and later labs reuse it.

To stop, close the browser tab and press Ctrl+C twice in the terminal.

### If something goes wrong

| Problem | Try |
|---|---|
| "conda is not recognized" or `conda: command not found` | Close the terminal and open a new one. Still not found? Use the fix on the [ANN install page](../ArtificialNeuralNetworks/install-conda-and-orange.html) |
| `environment.yml` not found | You are not in the package folder. Go back to step 2. |
| Windows: every kernel dies at start with `Bad file descriptor (... epoll.cpp ...)` | Run `conda run -n codata26 pip install --force-reinstall --no-deps pyzmq==27.3.0`, then start JupyterLab again. |
| A cell fails after you changed an earlier one | *Kernel → Restart Kernel and Run All Cells*. |
| `raw file changed!` in the first cell | A data file was edited. Unzip the package again. |

## Option 2: Google Colab (nothing to install)

You need a Google account. Colab runs the notebook on Google's computers.

1. Download the package and unzip it into the `sords` folder on your Desktop.
2. Go to https://colab.research.google.com and choose *File → Upload notebook*. Pick the notebook you need from the package's `notebooks/participant/` folder.
3. Run the **first cell**. On Colab it downloads the course files (3 to 5 MB) and prints `Colab: course files ready`.
4. Run the rest of the notebook as usual (*Runtime → Run all*). The D0 self-test prints **READY ✓** here too.

Good to know on Colab:

* **Each notebook starts on a fresh machine.** Files saved by one lab are not there when you open the next one. The labs handle this: when your own result from the previous lab is missing, they load the prepared recovery checkpoint instead. There is no penalty, but say in your write-up which results came from a checkpoint.
* **Download what you want to keep.** Files disappear when the Colab session ends. Use the *Files* panel on the left (folder icon) and download your `outputs/` files before you close the notebook.
* **Numbers may differ slightly.** Colab has its own versions of pandas and scikit-learn, so some counts or scores can differ a little from the workbook. The method and the questions are the same.

## Which option should I use?

| | Course JupyterLab | Your computer (conda) | Google Colab |
|---|---|---|---|
| Setup | none | about 15 minutes, once | none |
| Your results carry over to the next lab and to Day 2 | yes | yes | no (checkpoints are used) |
| Same package versions as the workbook | yes | yes | close, not identical |
| Works without the course account | no | yes | yes |

Tested on 2026-11-19: all notebooks in both packages on macOS (Apple Silicon) with the conda environment and on Google Colab; the Colab first cell was tested by uploading Day 1 L2 and Day 2 L5; `conda env create` and `conda run ... jupyter lab` as written above on macOS. Not yet tested on Windows or Linux laptops.
