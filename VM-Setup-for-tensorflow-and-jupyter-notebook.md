## Virtual environments
Anaconda uses virtual environments. Be sure you are in the tf virtual environment when doing tensorflow-related things. That should look like `(tf) hleonard@hleonard-024:$ `. To get into tf, use `conda activate tf`. To leave, use `conda deactivate`.

## First time setup process

1) Download anaconda from :  https://www.anaconda.com/distribution/

2) Login with 
```
ssh hleonard@129.128.215.225
```
3) Copy anaconda shell script to the VM with
```
scp Anaconda3-2019.10-Linux-x86_64.sh hleonard@129.128.215.225:/home/hleonard/
```
4) Run the bash script to install Anaconda on the VM with
```
bash Anaconda3-2019.10-Linux-x86_64.sh
```
Press enter many times, and agree to anything it suggests.

5) Restart terminal to reset environment variables with
```
exit
ssh hleonard@129.128.215.225
```
6) Install tensorflow and create a tensorflow virtual environment with
```
conda create -n tf tensorflow
```

7) Install Pillow in tf virtual environment
```
conda install -c anaconda pillow
```
8) Alter Jupyter notebook configurations to allow it to be opened by anything by creating and editing the config file.
```
jupyter notebook --generate-config
vim .jupyter/jupyter_notebook_config.py
```
Find `#c.NotebookApp.ip = 'localhost' and change it to c.NotebookApp.ip = '*'`
`:wq!` to save.

9) Exit to get to local terminal
```
exit
```
10) Use port forwarding to run jupyter notebook on your local machine
```
ssh -N -f -L localhost:8888:localhost:8888 hleonard@129.128.215.225
```
Now, we can use localhost:8888 to access the server.

11) Create and add public key to git
```
ssh-keygen -o 
cat .ssh/id_rsa.pub
```
And copy to https://github.com/settings/keys

12) Clone the repo or pull to get new Machine Learning code
```
conda activate tf
git clone git@github.com:FDSMPS/Image-Classification-Training.git
git pull
```
13) Getting the zipfile of the dataset from the google drive (after share settings have been changed in google drive). The directory should be in Image Classification Training.
```
wget --load-cookies /tmp/cookies.txt "https://docs.google.com/uc?export=download&confirm=$(wget --quiet --save-cookies /tmp/cookies.txt --keep-session-cookies --no-check-certificate 'https://docs.google.com/uc?export=download&id=1PwPk3q7HXqBrMhsGJyHGJ-uzvV39kg-Q' -O- | sed -rn 's/.*confirm=([0-9A-Za-z_]+).*/\1\n/p')&id=1PwPk3q7HXqBrMhsGJyHGJ-uzvV39kg-Q" -O DatasetZip && rm -rf /tmp/cookies.txt
```

13) Run the model training with 
```
python FaceDetection_TrainModel.py 
```

