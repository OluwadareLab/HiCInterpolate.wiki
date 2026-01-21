# Installation and Environment Setup

We recommend using **Python 3.9** along with the package versions listed below. For best reproducibility, we also recommend using the provided **Docker image** from our remote repository.

---

## Required Packages

- `torch==2.1.1+cu118`
- `torchvision==0.16.1+cu118`
- `torchaudio==2.1.1+cu118`  
  `--extra-index-url https://download.pytorch.org/whl/cu118`
- `torch-geometric==2.5.3`
- `torch-scatter==2.1.2`
- `torch-sparse==0.6.18`
- `torch-cluster==1.6.3`
- `torch-spline-conv==1.2.2`
- `tensorflow==2.15.0`
- `cupy-cuda12x==13.3.0`
- `cugraph-cu12`  
  `--extra-index-url https://pypi.nvidia.com`
- `numpy==1.26.0`
- `scipy==1.15.1`
- `pandas==2.2.3`
- `matplotlib==3.9.4`
- `scikit-learn==1.6.1`
- `seaborn==0.13.2`
- `networkx==3.2.1`
- `tqdm==4.65.0`
- `torchmetrics==1.7.1`
- `omegaconf==2.3.0`
- `lpips`

---

## Optional Packages

Required only for converting `.hic` / `.cool` files into n×n matrices:

- `hic-straw==1.3.1`
- `cooler==0.10.3`

---

## Installation Methods

---

## Option 1: Pip Installation

```bash
git clone https://github.com/OluwadareLab/HiCInterpolate.git
cd HiCInterpolate
python3 -m pip install -r requirements.txt
```

---

## Option 2: Conda Installation

```bash
git clone https://github.com/OluwadareLab/HiCInterpolate.git
cd HiCInterpolate
conda env create -f environment.yml
conda activate hicinterpolate
```

---

## Option 3: Docker Installation (Recommended)

### Build Docker Image Locally

```bash
git clone https://github.com/OluwadareLab/HiCInterpolate.git
cd HiCInterpolate
docker build -t hicinterpolate .
```

---

### Run the Docker Container

```bash
docker run -itd --gpus all --privileged \
  -v ${PWD}:${PWD} \
  --name hicinterpolate \
  hicinterpolate:latest
```

```bash
docker exec -it hicinterpolate bash
python3 -m pip install -r requirements.txt
```

---

### Notes

- Docker is recommended for CUDA and PyTorch compatibility.
- Ensure NVIDIA drivers and `nvidia-container-toolkit` are installed on the host system.
