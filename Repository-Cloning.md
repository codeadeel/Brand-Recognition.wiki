It is required to download trained resources from storage bucket. The cloning and setup procedure for this repository is given below:

```bash
# To clone repository
git clone https://github.com/codeadeel/Brand-Recognition.git
# To download trained resources
cd ./Brand-Recognition
wget -O ./Resources/ffmpeg https://storage.googleapis.com/codeadeel-github/Generic/ffmpeg
wget -O ./Resources/youtube-dl https://storage.googleapis.com/codeadeel-github/Generic/youtube-dl
wget -O ./Resources/resnet18-f37072fd.pth https://storage.googleapis.com/codeadeel-github/Brand-Recognition/resnet18-f37072fd.pth
wget -O ./Resources/Embeddings https://storage.googleapis.com/codeadeel-github/Brand-Recognition/Embeddings
```

[gdown link]: https://github.com/wkentaro/gdown