# PathMNIST CNN Hyperparameter Study

This project examines how learning rate and weight decay affect a convolutional neural network’s classification of colorectal tissue images from PathMNIST.

## Research question

How do learning rate and weight decay affect validation and test performance for a compact CNN trained on PathMNIST?

## Dataset

PathMNIST contains nine colorectal tissue classes. The images are RGB and resized to 28 × 28 pixels. The official splits used in this project contain 89,996 training images, 10,004 validation images, and 7,180 test images.

The training and validation sets come from NCT-CRC-HE-100K. The test set comes from CRC-VAL-HE-7K, collected at a separate clinical center. Images were standardized by RGB channel using means and standard deviations calculated from the training set.

## Model and experiment

The model has three convolutional layers with 32, 64, and 128 filters, followed by adaptive average pooling and a fully connected output layer. It was trained with AdamW and cross-entropy loss.

The experiment tested a 3 × 3 grid of hyperparameters across three random seeds, for 27 runs total.

| Parameter | Values |
|---|---|
| Learning rate | 0.0001, 0.001, 0.01 |
| Weight decay | 0, 0.0001, 0.01 |
| Random seeds | 42, 123, 456 |
| Training budget | 30 epochs per run |

For each run, the checkpoint with the lowest validation loss was retained. The configuration was selected using mean validation macro-F1 across the three seeds. The test set was used only to evaluate the selected configuration.

## Main findings

The learning rate of 0.001 had the highest observed mean validation macro-F1, at 0.969. Differences among the three weight-decay settings at that learning rate were small. The selected configuration used a learning rate of 0.001 and weight decay of 0.01.

On the test set, that configuration achieved mean macro-F1 of 0.775 and accuracy of 0.836 across the three seeds. Debris, cancer-associated stroma, and smooth muscle had the lowest mean F1 scores. The most frequent error was debris classified as smooth muscle.

Paired statistical tests did not identify significant parameter differences after correction. With only three paired seeds, the smallest attainable two-sided exact p-value was 0.25, so the tests had limited ability to distinguish effects.

## Repository contents

- `CMPB5002_Final_Complete_Analyses.ipynb` contains the experiment and analysis.
- `requirements.txt` file contains the package versions used to run the notebook.

## Running the notebook

The notebook was developed in Google Colab using a CUDA-enabled GPU for training. Install the required packages listed in `requirements.txt`, then open the notebook in Colab or a compatible Jupyter environment.

The notebook’s analysis section reads saved run results from the `PathMNIST_Project` directory. To reproduce the analysis, make that directory available or update the notebook paths. To rerun training, enable the training section and set an appropriate output directory. A GPU is recommended for training.

The notebook uses the MedMNIST interface to access PathMNIST. The dataset does not need to be committed to this repository.

## References

- LeCun, Y. et al. (1998). [Gradient-based learning applied to document recognition](https://doi.org/10.1109/5.726791).
- Kather, J. N. et al. (2019). [Predicting survival from colorectal cancer histology slides using deep learning](https://doi.org/10.1371/journal.pmed.1002730).
- Loshchilov, I. and Hutter, F. (2019). [Decoupled weight decay regularization](https://openreview.net/forum?id=Bkg6RiCqY7).
- Tsai, M.-J. and Tao, Y.-H. (2021). [Deep learning techniques for the classification of colorectal cancer tissue](https://doi.org/10.3390/electronics10141662).
- Yang, J. et al. (2023). [MedMNIST v2: A large-scale lightweight benchmark for 2D and 3D biomedical image classification](https://doi.org/10.1038/s41597-022-01721-8).
