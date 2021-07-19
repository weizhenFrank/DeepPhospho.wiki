* Content


# <span id="setup">Setup DeepPhospho</span>

## <span id="Basic steps">Basic steps</span>

### <span id="get">Get DeepPhospho</span>

* The direct way to get DeepPhospho is to clone this repository via git or download this repository on GitHub page

  ```
  # Clone this repo
  git clone https://github.com/weizhenFrank/DeepPhospho.git
  # or download repo
  https://github.com/weizhenFrank/DeepPhospho
  ```

* We also provided a zip file in [release page](https://github.com/weizhenFrank/DeepPhospho). This file packaged not only DeepPhospho source code, but also a python enviroment which contains all required packages for DeepPhospho. But what should be noticed is this file will be very large compared to source code only, since pytorch and its dependencies take much space

### <span id="python_env">Setup python environment</span>

* If you downloaded the zip file on GitHub release page, please skip this step

* DeepPhospho relies on PyTorch and some common packages like numpy. If you want to use DeepPhospho desktop, wxpython is also required.

* We provided a conda enviroment config file to make the installation of required packages easily. Please find the yaml file in the DeepPhospho main folder, named DeepPhospho_ENV.yaml

  ```shell
  # use the following command to create a conda enviroment with required packages
  conda env create -f DeepPhospho_ENV.yaml -n deep_phospho
  ```

## <span id="Optional steps">Optional steps</span>

### <span id="down_pretain">Download pre-trained model parameters</span>

* We would recommand to do fine-tuning on pre-trained model weights instead of training a new one from scratch, since this will make the training easier

* Here, we provided five groups of pre-trained weights, and each group contains one ion intensity model and five RT models (for ensemble). The last four groups are based (fine-tuned) on the first one. And the middle three groups are those used in our paper. All five groups are stored in [PRIDE](https://www.ebi.ac.uk/pride/archive/projects/PXD025112) (with prefix `DeepPhosphoModels-`) and the first one is additionally stored in [Google drive](https://drive.google.com/drive/folders/1ETJEG-8lobVJWaYOBMnqUL1G5dUHRI2B)

  * PretrainParams: this one is recommanded to use if you want to do fine-tuning with your own data
  * U2OS_DIA
  * RPE1_DIA
  * Dilution_DIA
  * RPE1_DDA

* We would also recommand to arrange the downloaded pre-trained weights of **PretrainParams** as following structure in DeepPhospho main folder, which matches the default setting in current config files and can be automatically detected by DeepPhospho runner or DeepPhospho desktop

  ```
  DeepPhospho
  |---- PretrainParams
  	|---- IonModel
  		|---- best_model.pth
  	|---- RTModel
  		|---- 4.pth
  		|---- 5.pth
  		|---- 6.pth
  		|---- 7.pth
  		|---- 8.pth
  ```

### <span id="use_gpu">Use GPU</span>

* DeepPhospho can be runned with GPU or with only CPU
* To use GPU, please confirm the information of your device and install suitable drive ([CUDA](https://developer.nvidia.com/cuda-downloads) (10.1 is recommended if you would like to use the conda enviroment provided in this repository) and [cuDNN](https://developer.nvidia.com/cudnn))

