# Student Guide: CNN-Based Rock-Paper-Scissors Classification

## What This Assignment Is About

In this assignment, you will build image classifiers for Rock-Paper-Scissors
hand gestures. The goal is to train models that classify images into three
classes:

- `paper`
- `rock`
- `scissors`

You will work in a Jupyter notebook on Google Colab. The notebook provides the
setup and dataset download code. Your task is to complete the model, training,
evaluation, and analysis sections.

## Main Notebook

Open and complete this file:

```text
RPS_CNN_Assignment_Student.ipynb
```

This is the student version of the assignment. It contains instructions, TODO
blocks, and comments that explain what you need to implement.

## What You Will Do

The notebook asks you to complete the following parts:

1. Load the Rock-Paper-Scissors dataset with `ImageFolder` and `DataLoader`.
2. Visualize example training images.
3. Build a custom CNN classifier from scratch.
4. Train and validate the custom CNN.
5. Plot learning curves and compute a confusion matrix.
6. Visualize correct predictions and mistakes or low-confidence predictions.
7. Fine-tune an ImageNet-pretrained ResNet18 model.
8. Compare the custom CNN with the pretrained ResNet18.
9. Upload your own external hand images and test both models.
10. Discuss how well the models generalize beyond the original dataset.

## Recommended Environment

Use Google Colab with GPU enabled.

To enable GPU:

1. Open the notebook in Google Colab.
2. Click `Runtime`.
3. Click `Change runtime type`.
4. Set `Hardware accelerator` to `T4 GPU` or another available GPU.
5. Click `Save`.

Colab GPU access has free usage limits. If your GPU quota is exhausted or no GPU is available, you may run the notebook on CPU. CPU execution is acceptable, but training will be slower than GPU execution.

## How To Open The Notebook In Colab

You will receive a zip file for this assignment. The zip file contains this
guide and the student notebook.

To open the notebook:

1. Download the assignment zip file to your computer.
2. Unzip the file.
3. Go to <https://colab.research.google.com/>.
4. Click `File -> Upload notebook`.
5. Select `RPS_CNN_Assignment_Student.ipynb` from the unzipped folder.
6. After it opens, click `File -> Save a copy in Drive` so you can edit and run
   your own copy.

## How To Run The Notebook

Run the notebook from top to bottom.

Recommended workflow:

1. Read the assignment introduction and submission requirements.
2. Run the provided setup and data-download cells.
3. Complete each TODO block in order.
4. After completing a section, run the cell immediately to catch errors early.
5. When all sections are complete, click `Runtime -> Run all`.
6. Check that all required outputs are visible in the notebook.

Important: do not skip earlier cells. Later cells depend on variables created
by earlier cells, such as datasets, models, transforms, and evaluation results.

## External Image Test

Near the end of the notebook, you will test the trained models on your own hand
images.

Use clear filenames with this format:

```text
<label>_<id>.jpg
```

Examples:

```text
rock_0001.jpg
paper_0002.jpg
scissors_0003.jpg
thumbs_up_0004.jpg
four_fingers_0005.jpg
```

Images labeled `rock`, `paper`, or `scissors` are in-class examples. Images
with other labels, such as `thumbs_up` or `four_fingers`, are out-of-class
examples. The model will still be forced to predict one of the three known
classes, so you should discuss these cases separately in your report.

## What To Submit

Submit one zip file named with this format:

```text
FullName_StudentID.zip
```

For example:

```text
AlexChen_2026123456.zip
```

Your zip file must contain exactly these two files:

1. A fully executed `.ipynb` notebook.
2. A separate PDF report.

Do not include the dataset, model weights, or zipped output folders in your
submission zip.

## How To Save Your Executed Notebook

After finishing your Colab run:

1. Make sure every required cell has been run.
2. Check that outputs are visible, including training logs, plots, confusion
   matrix, validation examples, and external-image predictions.
3. Click `File -> Save`.
4. Click `File -> Download -> Download .ipynb`.
5. Put the downloaded `.ipynb` file and your PDF report into one zip file.
6. Rename the zip file using the required format: `FullName_StudentID.zip`.

Colab sessions can disconnect or reset. Download your executed notebook after
finishing the run so your outputs are preserved.

## PDF Report Requirements

Submit a separate PDF report inside your final zip file, about 2-4 pages long. The report should summarize
your method, results, and analysis. Do not paste all code into the report.

Your report should include:

1. Dataset inspection: train/validation class counts, a sample image grid, and
   2-3 observations about the dataset.
2. Custom CNN: a brief architecture description, training settings, final
   validation accuracy, and final validation loss.
3. Evaluation: learning curves, confusion matrix, correct/error or
   low-confidence examples, and a short interpretation.
4. ImageNet ResNet18 comparison: validation accuracy/loss comparison with the
   custom CNN, and a short explanation of why transfer learning may help.
5. External image testing: uploaded image examples or prediction grid,
   predicted labels and confidence scores, in-class external accuracy for
   `rock/paper/scissors`, and separate discussion of out-of-class hand poses.
6. Reflection: whether high validation accuracy is enough to prove robustness,
   and one concrete dataset or model change that could improve real-world
   performance.

## Common Issues

- If a variable is undefined, run the earlier cells in order.
- If training is very slow, check that the Colab runtime is using a GPU.
- If uploaded images do not have labels, check the filename format.
- If Colab disconnects, reconnect and run the notebook again from the top.
- If a plot does not appear in the PDF report, take a screenshot from the
  executed notebook or use the saved image in `outputs_rps_cnn`.
