We recommend using **Python 3.9** and the following packages with the mentioned version. We recommand to use Docker images from our remote repository.

## Required packages
We recommand to use Python 3.9 and the following packages with the mentioned version.

* torch==2.1.1+cu118
* torchvision==0.16.1+cu118
* torchaudio==2.1.1+cu118 --extra-index-url https://download.pytorch.org/whl/cu118
* torch-geometric==2.5.3
* torch-scatter==2.1.2
* torch-sparse==0.6.18
* torch-cluster==1.6.3
* torch-spline-conv==1.2.2
* tensorflow==2.15.0
* cupy-cuda12x==13.3.0
* cugraph-cu12 --extra-index-url https://pypi.nvidia.com
* numpy==1.26.0
* scipy==1.15.1
* pandas==2.2.3
* matplotlib==3.9.4
* scikit-learn==1.6.1
* seaborn==0.13.2
* networkx==3.2.1
* tqdm==4.65.0
* torchmetrics==1.7.1
* omegaconf==2.3.0
* lpips

Optional: for converting *.hic/.cool* files into nXn matrix.
* hic-straw==1.3.1
* cooler==0.10.3

## Pip
1. First, clone the git repository
   ```
   git clone https://github.com/OluwadareLab/HiCInterpolate.git
   cd HiCInterpolate
   ```
2. Run the following command to install all the pip packages.
   ```
   python3 -m pip install -r requirements.txt
   ``` 

## Conda
1. First, clone the git repository
   ```
   git clone https://github.com/OluwadareLab/HiCInterpolate.git
   cd HiCInterpolate
   ```
2. Run the following command to create conda environment with all dependencies.
   ```
   conda env create -f environment.yml
   ``` 
3. Activate conda environment
   ```
   conda activate hicinterpolate
   ```

## Docker
1. You can build the HiCInterpolate Docker image locally, or you can pull from our remote Repository
    * Build image in local
        1. Clone the git repository
        ```
        git clone https://github.com/OluwadareLab/HiCInterpolate.git
        cd HiCInterpolate
        ```
        2. Build Docker image 
        ```
        docker build -t hicinterpolate .
        ```
    * Clone image from remote
        1. Clone the HiCInterpolate image from our Docker repository

2. Run the HiCInterpolate container and mount the present working directory to the container using 
   ```
   docker run -itd --gpus all --privileged -v ${PWD}:${PWD} --name hicinterpolate hicinterpolate:latest
   ```
3. Enter into HiCInterpolate container using 
   ```
   docker exec -it hicinterpolate bash
   ```
4. Install packages
   ```
   python3 -m pip install -r requirements.txt
   ```