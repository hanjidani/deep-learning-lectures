# Deep Learning Lecture Notebooks

Ten short notebooks for teaching deep learning, starting from basic Python and ending with the attention mechanism. Each one opens in Google Colab or Jupyter.

| # | Notebook | What it covers |
|---|---|---|
| 1 | [Python lists](01_python_lists.ipynb) | Creating and working with lists |
| 2 | [Loops and functions](02_loops_and_functions.ipynb) | `for` and `while` loops, writing functions |
| 3 | [Tuples, sets, dictionaries, files](03_tuples_sets_dicts_files.ipynb) | The other built-in collections, and files |
| 4 | [Classes and iterators](04_python_classes_and_iterators.ipynb) | Object-oriented Python, iterators, scopes |
| 5 | [NumPy and pandas](05_numpy_pandas.ipynb) | Arrays and tables |
| 6 | [Linear regression](06_linear_regression.ipynb) | A PyTorch training loop, applied to Moore's law |
| 7 | [Linear classification](07_linear_classification.ipynb) | A linear classifier in PyTorch |
| 8 | [MNIST classification](08_mnist_classification.ipynb) | Logistic regression and an MLP, learning curves, confusion matrix |
| 9 | [CNN on CIFAR-10](09_cnn_cifar10.ipynb) | A small convolutional network, augmentation, global average pooling |
| 10 | [Attention](10_attention.ipynb) | Queries, keys and values, scaled dot-product and multi-head attention in NumPy |

## Running them

Open a notebook in Colab, or install the packages locally:

```bash
pip install jupyter numpy pandas matplotlib torch torchvision scikit-learn seaborn
```

MNIST, CIFAR-10 and the Moore's law data are downloaded when the notebooks run. Most notebooks include saved outputs, so you can read them without running anything.

## Credit

The Moore's law data comes from [lazyprogrammer/machine_learning_examples](https://github.com/lazyprogrammer/machine_learning_examples).

## Related

[Theory of Deep Learning](https://hanjidani.github.io/todl-course/) is a separate course on the mathematics behind these models.
