# Overview of OpenVINO Runtime Python API
![OpenVINO_Python_Architecture](https://user-images.githubusercontent.com/52686861/163775265-f50060dd-8228-4806-a91d-3c8ac3a74cc6.jpg)


All Python API for OpenVINO Runtime related code are put in [bindings/python](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python). 
* [pyngraph](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/compatibility/pyngraph) which provided all ngraph related APIs.
* [OpenVINO Python APIs](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino) which provided simple Python APIs to load/configure plugins, perform inference and so on. The base component [pyopenvino](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/pyopenvino) finished the wrap job from C++ interface to Python.
