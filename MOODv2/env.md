### Environment
```bash
conda create -p /aifs4su/hansirui_2nd/lidezhi/env/moodv2 python=3.10
conda activate /aifs4su/hansirui_2nd/lidezhi/env/moodv2
pip install torch==2.4.1 torchvision==0.19.1 torchaudio==2.4.1 --index-url https://download.pytorch.org/whl/cu121

pip install openmim

git clone https://github.com/open-mmlab/mmpretrain.git
cd mmpretrain
mim install -e .

pip install scipy scikit-learn
```

下载预训练模型：
```bash
wget https://huggingface.co/JingyaoLi/MOODv2/blob/main/pretrain/beitv2-base.pth
```

快速运行代码：
```bash
python src/demo.py \
  --img_path imgs/DTD_cracked_0004.jpg \
  --cfg configs/beit-base-p16_224px.py \
  --checkpoint pretrain/beitv2-base.pth \
  --fc data/fc.pkl \
  --id_train_feature data/imagenet_train.pkl \
  --id_val_feature data/imagenet_test.pkl \
  --methods MSP MaxLogit Energy Energy+React ViM Residual GradNorm Mahalanobis
```

### Dataset

#### Login to Kaggle

如果你需要下载ILSVRC2012数据集，需要先登录Kaggle，然后参与比赛，获取数据集。[ILSVRC2012](https://www.kaggle.com/competitions/imagenet-object-localization-challenge/data)


You can define a shell environment variable KAGGLE_CONFIG_DIR to change this location to $KAGGLE_CONFIG_DIR/kaggle.json (on Windows it will be %KAGGLE_CONFIG_DIR%\kaggle.json).

#### Download the dataset
```bash
wget https://image-net.org/data/ILSVRC/2012/ILSVRC2012_img_train.tar
wget https://image-net.org/data/ILSVRC/2012/ILSVRC2012_img_val.tar
wget https://image-net.org/data/ILSVRC/2012/ILSVRC2012_img_test_v10102019.tar
```
#### Download the feature and classifier weights

```bash
wget https://huggingface.co/JingyaoLi/MOODv2/resolve/main/data/fc.pkl
wget https://huggingface.co/JingyaoLi/MOODv2/resolve/main/data/imagenet_train.pkl
wget https://huggingface.co/JingyaoLi/MOODv2/resolve/main/data/imagenet_test.pkl
```
