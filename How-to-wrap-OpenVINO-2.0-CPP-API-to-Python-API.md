## Depends on pybind11
OpenVINO adopted a lightweight header-only library [**pybind11**](https://github.com/pybind/pybind11/tree/d71ba0cb73616c493d35699a8a9283aa64ef0f6b) to expose C++ types in Python, which mainly to create Python bindings of existing C++ code. The detail of pybind11 please refer to [pybind11.readthedocs.io](https://pybind11.readthedocs.io/en/latest/)

## Example: wrap an OpenVINO 2.0 C++ API to Python API
A simple example about how to wrap OpenVINO API in Python will be shown here. 

* Step 1: Explicit the interface of OpenVINO will be wrap to Python, the interface can be complemented by users or the existed API in OpenVINO.

   For example, ov::Core API "[std::map<std::string, Version> get_versions(const std::string& device_name) const](https://github.com/openvinotoolkit/openvino/blob/22398ac9cd6c945127ff8732dba7208a8ffe686d/src/inference/include/openvino/runtime/core.hpp#L69)" will be wrap to Python here: 
   ```cpp
   * @brief Returns device plugins version information.
   * Device name can be complex and identify multiple devices at once like `HETERO:CPU,GPU`;
   * in this case, std::map contains multiple entries, each per device.
   *
   * @param device_name Device name to identify a plugin.
   * @return A vector of versions.
   std::map<std::string, Version> get_versions(const std::string& device_name) const;
   ```
* Step 2: enable pybind11, include pybind11 header file & create related python module:
   
   For ov::Core API "[get_versions](https://github.com/openvinotoolkit/openvino/blob/22398ac9cd6c945127ff8732dba7208a8ffe686d/src/inference/include/openvino/runtime/core.hpp#L69)", the statement at [pyopenvino/pyopenvino.cpp](https://github.com/openvinotoolkit/openvino/blob/master/src/bindings/python/src/pyopenvino/pyopenvino.cpp):
   ```cpp
   #include <pybind11/pybind11.h>    // include the header of pybind11
   namespace py = pybind11;          // using the name space of pybind11
   PYBIND11_MODULE(pyopenvino, m){   // create python module
      regclass_Core(m);              // related OpenVINO ov::Core related APIs (including API "get_versions")
   }
   ```
* Step 3: Wrap OpenVINO C++ interface to Python:

   For ov::Core API "[get_versions](https://github.com/openvinotoolkit/openvino/blob/22398ac9cd6c945127ff8732dba7208a8ffe686d/src/inference/include/openvino/runtime/core.hpp#L69)", the wrap define at [pyopenvino/core/core.cpp](https://github.com/openvinotoolkit/openvino/blob/master/src/bindings/python/src/pyopenvino/core/core.cpp):
   ```cpp
   void regclass_Core(py::module m) {
       py::class_<ov::Core, std::shared_ptr<ov::Core>> cls(m, "Core");
       .......
       cls.def("get_versions",                        // the name of Python API
               &ov::Core::get_versions,               // the implement of Python API with C++
               py::arg("device_name"),                // the parameters
               R"(                                    // the Python API description, which will be show in Python "help(get_versions)"
                   Returns device plugins version information.

                   :param device_name: Device name to identify a plugin.
                   :type device_name: str
                   :return: Plugin version information.
                   :rtype: Dict[str, openvino.runtime.Version]
               )");
   }
   ```
* Step 4: Add functional test for the new Python API:
   
   For ov::Core API "[get_versions](https://github.com/openvinotoolkit/openvino/blob/22398ac9cd6c945127ff8732dba7208a8ffe686d/src/inference/include/openvino/runtime/core.hpp#L69)", the test define at [python/tests/test_inference_engine/test_core.py](https://github.com/openvinotoolkit/openvino/blob/master/src/bindings/python/tests/test_inference_engine/test_core.py)
   ```cpp
   def test_get_version(device):
       ie = Core()
       version = ie.get_versions(device)
       assert isinstance(version, dict), "Returned version must be a dictionary"
       assert device in version, "{} plugin version wasn't found in versions"
       assert hasattr(version[device], "major"), "Returned version has no field 'major'"
       assert hasattr(version[device], "minor"), "Returned version has no field 'minor'"
       assert hasattr(version[device], "description"), "Returned version has no field 'description'"
       assert hasattr(version[device], "build_number"), "Returned version has no field 'build_number'"
   ```
For now, an OpenVINO C++ interface had been wrapt to a Python interface. 