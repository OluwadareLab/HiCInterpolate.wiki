# HiCInterpolate Setup and Usage Guide

## Clone Repository

```bash
git clone https://github.com/OluwadareLab/HiCInterpolate.git
cd HiCInterpolate
```

## Environment Setup

You can choose one of the following methods:

### Option A: Docker (Recommended)

#### 1. Build Docker Image or Pull it from Docker Hub:

```bash
docker build -t hicinterpolate .
```
OR 

```bash
docker pull oluwadarelab/hicinterpolate
```

#### 2. Create Docker Container

```bash
docker run -itd --gpus all -v ${PWD}:${PWD} --name hicinterpolate hicinterpolate:latest
```
OR
```bash
docker run -itd --gpus all -v ${PWD}:${PWD} --name hicinterpolate oluwadarelab/hicinterpolate
```

#### 3. Enter Docker Container

```bash
docker exec -it hicinterpolate bash
```

### Option B: Conda Environment

```bash
conda create -n hicinterpolate python=3.9 -y
conda activate hicinterpolate
pip install --upgrade pip
pip install -r requirements.txt
```

### Option C: Pip Only

```bash
pip install --upgrade pip
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install -r requirements.txt
```

# Run HiCInterpolate

## Train HiCInterpolate

### Run in Distributed Environment

```bash
torchrun --standalone --nproc_per_node=2 hicinterpolate.py --distributed --train --test --config config
```

* Training configuration file: `config/config.yaml`
* To create your own dataset, use: `utils/cool_to_square_matrix.py`

### Output

* Outputs are in the `output` folder specified in the config file.
* Subfolder created with the same name as the config file.
* Best model weights: `hicinterpolate_64.pt`
* Last model snapshot: `hicinterpolate_64_snapshot.pt`

## Run the Model (Inference)

```bash
torchrun inference.py --config config
```

* Inference config: `src/inference/config.yaml`
* To create your inference dataset: `utils/inf_cool_to_square_matrix.py`

### Output

* Outputs are in `output/inference/<config_name>/`
* Output file: `inferenced.npy`

# Run Downstream Analysis

### A/B Compartment

```bash
python dsa.py -ab -i /path/to/input.txt -o /path/to/output -r 10000 -sc 500 -ec 1000
```

### Chromatin Loops

```bash
python dsa.py -l -i /path/to/input.txt -o /path/to/output -r 10000 -c 21 -g hg38
```

### TADs

```bash
python dsa.py -t -i /path/to/input.txt -o /path/to/output -r 10000
```

### 3D Structure

```bash
docker pull oluwadarelab/hicgnn:latest
docker run --rm -it --name hicgnn_cont -v ${PWD}:/HiC-GNN oluwadarelab/hicgnn
python HiC-GNN_main.py /path/to/input.txt
```

* More details: [[HiC-GNN GitHub](https://github.com/OluwadareLab/HiC-GNN)](https://github.com/OluwadareLab/HiC-GNN)