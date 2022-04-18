# Overview of OpenVINO Runtime Python API
This API provides a simplified Python interface for OpenVINO Runtime that allows you to:

* Handle the models
* Load and configure Inference Engine plugins based on device names
* Perform inference in synchronous and asynchronous modes with arbitrary number of infer requests (the number of infer requests may be limited by target device capabilities)

## OpenVINO Runtime Python architecture

![OpenVINO_Python_Architecture](https://user-images.githubusercontent.com/52686861/163775265-f50060dd-8228-4806-a91d-3c8ac3a74cc6.jpg)




All Python APIs for OpenVINO Runtime related code are put in [bindings/python](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python). 
* [pyngraph](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/compatibility/pyngraph) which provided all ngraph related APIs.
* [OpenVINO Python APIs](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino) which provided simple Python APIs to load/configure plugins, perform inference and so on. The base component [pyopenvino](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/pyopenvino) finished the wrap job from C++ interface to Python.