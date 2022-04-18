# Overview of OpenVINO Runtime Python API
This API provides a simplified Python interface for OpenVINO Runtime that allows you to:

* Handle the models
* Load and configure Inference Engine plugins based on device names
* Perform inference in synchronous and asynchronous modes with arbitrary number of infer requests (the number of infer requests may be limited by target device capabilities)

## OpenVINO Runtime Python architecture

![OpenVINO_Python_Architecture](https://user-images.githubusercontent.com/52686861/163775265-f50060dd-8228-4806-a91d-3c8ac3a74cc6.jpg)




All Python APIs for OpenVINO Runtime related code are put in [bindings/python](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python). 
* [pyngraph](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/compatibility/pyngraph) which provides all ngraph operations related Python APIs, including node, input, output, shape and so on.
* [openvino/frontend](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino/frontend) provides all available OpenVINO frontends which allow to read model from native framework format(onnex, paddle, tensorflow).
* [openvino/helpers](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino/helpers) provides Python API "pack_data" & "unpack_data".
* [openvino/offline_transformations](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino/offline_transformations) provides Python API for the set of transformations which are used in low precision models.
* [openvino/preprocess](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino/preprocess) provides preprocess related Python APIs.
* [openvino/runtime](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/openvino/runtime) provides OpenVINO runtime APIs of core, model, inference, inference request and so on.
[pyopenvino](https://github.com/openvinotoolkit/openvino/tree/master/src/bindings/python/src/pyopenvino) implement the C++ interface wrap to Python job with [pybind11](https://github.com/pybind/pybind11/tree/d71ba0cb73616c493d35699a8a9283aa64ef0f6b).


## Supported OSes

Inference Engine Python\* API is supported on Ubuntu\* 18.04 and 20.04, CentOS\* 7.3 OSes, Raspbian\* 9, Windows\* 10
and macOS\* 10.x.

Supported Python* versions:

| Operating System | Supported Python\* versions: |
|:----- | :----- |
| Ubuntu\* 18.04  | 3.6, 3.7 |
| Ubuntu\* 20.04  | 3.6, 3.7, 3.8 |
| Windows\* 10 | 3.6, 3.7, 3.8 |
| CentOS\* 7.3 | 3.6, 3.7 |
| macOS\* 10.x  | 3.6, 3.7 |
| Raspbian\* 9  | 3.6, 3.7 |