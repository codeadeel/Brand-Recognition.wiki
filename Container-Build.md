Every component of architecture is containerized, so container building container and respective execution requires certain set of commands. Following commands can be used for respective container builds:

## Inference Server
Brand Recognition inference server is responsible of batched inference, results computation and handling of clients. It can track multiple clients and multiple input modes for inference from each client. To build the container, following command can be used:

```bash
docker build -t brand_recognition:server -f Build_Server .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Optional: Your Path to Embeddings File ]:/resources/Embeddings \
    -p [ Your Port to Expose Server ]:1235 \
    brand_recognition:server [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Optional: Your Path to Embeddings File ]:/resources/Embeddings \
    -p [ Your Port to Expose Server ]:1235 \
    codeadeel/brand_recognition:server [ Your Arguments ]
```

## Clients

### Embedding Generator
This client is used to generate embeddings for the scenes, by performing inference through server. If no embeddings are already available, then new feature store will be created else, existing embeddings will be updated. To build the container, following command can be used:

```bash
docker build -t brand_recognition:embeddings -f Embeddings_Client .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it
    -v [ Required: Your Path to Video File ]:/video.mp4 \
    -v [ Required: Your Directory Path to Save Generated / Updated Embeddings ]:/Output \
    -v [ Required / Optional : Your Path to Existing Binary Embedding File in Case of Update ]:/Embeddings:ro \
    brand_recognition:embeddings [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it
    -v [ Required: Your Path to Video File ]:/video.mp4 \
    -v [ Required: Your Directory Path to Save Generated / Updated Embeddings ]:/Output \
    -v [ Required / Optional : Your Path to Existing Binary Embedding File in Case of Update ]:/Embeddings:ro \
    codeadeel/brand_recognition:embeddings [ Your Arguments ]
```

### Live Stream Local Display
This client can be used to perform inference on live stream, and display results on local display, using .X11 socket. To build the container, following command can be used:

```bash
docker build -t brand_recognition:live_client -f Live_Client .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    brand_recognition:live_client [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    codeadeel/brand_recognition:live_client [ Your Arguments ]
```

### Live Stream Browser
This client can be used to perform inference on live stream, and display results through webpage. To build the container, following command can be used:

```bash
docker build -t brand_recognition:live_client_browser -f Live_Client_Browser .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    brand_recognition:live_client_browser [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    codeadeel/brand_recognition:live_client_browser [ Your Arguments ]
```

### Live Stream RTSP
This client can be used to perform inference on live stream, and display results through RTSP stream. To build the container, following command can be used:

```bash
docker build -t brand_recognition:live_client_rtsp -f Live_Client_RTSP .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    brand_recognition:live_client_rtsp [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    codeadeel/brand_recognition:live_client_rtsp [ Your Arguments ]
```

### Multi Live Stream Browser
This client can be used to perform inference on multiple live streams, and display results on through webpage. To build the container, following command can be used:

```bash
docker build -t brand_recognition:multi_live_browser -f Multi_Live_Client_Browser .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -p [ Optional: Your Port to Expose ]:80 \
    brand_recognition:multi_live_client_browser [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -p [ Optional: Your Port to Expose ]:80 \
    codeadeel/brand_recognition:multi_live_client_browser [ Your Arguments ]
```

### Multi Live Stream RTSP
This client can be used to perform inference on multiple live streams, and display results through RTSP stream. To build the container, following command can be used:

```bash
docker build -t brand_recognition:multi_live_rtsp -f Multi_Live_Client_RTSP .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -p [ Optional: Your Port to Expose ]:80 \
    brand_recognition:multi_live_client_rtsp [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -p [ Optional: Your Port to Expose ]:80 \
    codeadeel/brand_recognition:multi_live_client_rtsp [ Your Arguments ]
```

### Local Stream Local Display
This client can be used to perform inference on local video, and display results on local display, using .X11 socker. To build constainer, following command can be used:

```bash
docker build -t brand_recognition:video_client -f Video_Client .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File]:/video.mp4 \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    brand_recognition:video_client [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File]:/video.mp4 \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    codeadeel/brand_recognition:video_client [ Your Arguments ]
```

### Local Stream Browser
This client can be used to perform inference on local stream, and display results through webpage. To build the container, following command can be used:

```bash
docker build -t brand_recognition:video_client_browser -f Video_Client_Browser .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File]:/video.mp4 \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    brand_recognition:video_client_browser [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File]:/video.mp4 \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    codeadeel/brand_recognition:video_client_browser [ Your Arguments ]
```

### Local Stream RTSP
This client can be used to perform inference on local stream, and display results through RTSP stream. To build the container, following command can be used:

```bash
docker build -t brand_recognition:video_client_rtsp -f Video_Client_RTSP .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File]:/video.mp4 \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    brand_recognition:video_client_rtsp [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it \
    -v [ Required: Your Path to Video File]:/video.mp4 \
    -v [ Optional: Your Directory Path to Save Output ]:/Output \
    -p [ Optional: Your Port to Expose ]:80 \
    codeadeel/brand_recognition:video_client_rtsp [ Your Arguments ]
```