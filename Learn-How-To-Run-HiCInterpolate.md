# HiCInterpolate Usage Guide
We provided 3 environment setup options. You can choose one of them according to your preferences. We highly recommend using our prebuilt Docker image. Follow the steps one by one to get into HiCInterpolate.

## Step 1: Clone Repository
```bash
git clone https://github.com/OluwadareLab/HiCInterpolate.git
cd HiCInterpolate
```

## Step 2: Environment Setup
### Option A: Docker (Recommended)
  You can use our prebuilt Docker image or build it from scratch using the Dockerfile we provided.
  - Create HiCInterpolate Docker image:
    - Option (i): Use prebuilt Docker image (**Highly recommanded**):
      ```bash
      docker pull oluwadarelab/hicinterpolate
      ```
    - Option (ii): Build Docker image from scratch:
      ```bash
      docker build -t hicinterpolate .
      ```
  - Create Docker Container:
    ```bash
    docker run -itd --gpus all -v ${PWD}:${PWD} --name hicinterpolate oluwadarelab/hicinterpolate:latest
    ```
    OR
    ```bash
    docker run -itd --gpus all -v ${PWD}:${PWD} --name hicinterpolate hicinterpolate:latest
    ```
  - Enter Docker Container
    ```bash
    docker exec -it hicinterpolate bash
    ```

### Option B: Conda Environment
  - Create conda environment:
    ```bash
    conda create -n hicinterpolate -y
    ```
  - Activate your conda environment:
    ```bash
    conda activate hicinterpolate
    ```

### Option C: Python pip Environment
  - Create Python pip environment:
    ```bash
    pip install --upgrade pip
    ```
  - Activate your pip environment:
    ```bash
    pip install --upgrade pip
    ```
  - Install required dependencies:
    ```bash
    pip install --upgrade pip
    pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
    pip install -r requirements.txt
    ```
## Step 3: Data
In this step, you will prepare your dataset. HiCInterpolate requires a *64x64* square Hi-C contact matrix in *.npy* format from *nxn* full Hi-C contact matrix. To accelerate the process, we provided a utility script to convert .cool format Hi-C contact matrix into *nxn* Hi-C contact matrix, dividing them into *64x64* patch sizes. You will find cool_to_square_matrix.py under utils folder:

HiCInterpolate/
├── utils/
│   ├── cool_to_square_matrix.py


If you want our dataset used in this study to train our model, please download it from: [HiCInterpolate Dataset](https://doi.org/10.5281/zenodo.18319340)

## Train HiCInterpolate:
To train HiCInterpolate, first you need to define your configurations in config.yaml file. After that, run the training command to train HiCInterpolate.
- Prepare your config.yaml file:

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