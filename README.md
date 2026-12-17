# Deep Learning — Assignment 2

Four Jupyter notebooks covering time series forecasting, generative modeling, image captioning, and representation learning.

| Notebook | Topic |
| --- | --- |
| [01-pm25-forecasting.ipynb](01-pm25-forecasting.ipynb) | PM2.5 forecasting with a simple RNN and LSTM |
| [02-fashion-mnist-vae.ipynb](02-fashion-mnist-vae.ipynb) | Monte Carlo estimation, ELBO, and a Fashion-MNIST VAE |
| [03-shape-captioning.ipynb](03-shape-captioning.ipynb) | Synthetic image captioning with and without attention |
| [04-digit-representations.ipynb](04-digit-representations.ipynb) | PCA and four autoencoder variants on handwritten digits |

## Run

Use Python 3.10 or newer. Install the dependencies in a virtual environment:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

Open a notebook and run its cells from top to bottom. Training can take time; a CUDA GPU is used where supported. The first notebook downloads the PRSA air-quality dataset if its CSV is absent. The second downloads Fashion-MNIST to `data/`. The third generates its own images, and the fourth uses the digits dataset included with scikit-learn.

Notebook outputs are retained to show the results of the original runs. Results may vary slightly across hardware and library versions.
