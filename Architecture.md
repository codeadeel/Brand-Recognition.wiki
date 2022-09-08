The whole system is based on server-client architecture. This allows easy usablity and integration without multi accelaration devices and extra resource consumption.

## Macro Architecture
The macro architecture is shown below:

![Brand Recognition Macro Architecture][macro architecture]

The above macro architecture is based on following pointers:

* Everything is containerized.
* Embeddings can be generated using a client and request generator to server using GRPC.
* Generated embeddings with respective frames can be exported to persistent storage, later accessed by server.
* Output resources will be loaded by **Brand Recognition Inference Server**, and server will be ready for inference.
* Multiple clients can connect to a single server for inference in ***batched mode***, using GRPC.

## Micro Architecture
The micro architecture is also shown below:

![Brand Recognition Micro Architecture][micro architecture]

The above micro architecture is based on follwoing pointer:

* Everything is containerized.
* Input images will be converted to batches using batch handler.
* Batched of images will be sent to AI inference server using request handler.
* AI inference server handles batched inputs using GRPC with client identification.
* Input batch will be processed to CUDA tensor.
* Inference will be done on ***GPU / CPU*** in Pytorch.
* Results are returned to respective client using request handler.
* Request handler on the client side, processes results and make it ready for utilization.

[macro architecture]: https://github.com/codeadeel/Brand-Recognition/raw/main/MarkDown-Data/macro_architecture.jpg
[micro architecture]: https://github.com/codeadeel/Brand-Recognition/raw/main/MarkDown-Data/micro_architecture.jpg