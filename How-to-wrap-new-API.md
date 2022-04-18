## Depends on pybind11
OpenVINO adopted a lightweight header-only library [**pybind11**](https://github.com/pybind/pybind11/tree/d71ba0cb73616c493d35699a8a9283aa64ef0f6b) to expose C++ types in Python. The detail of pybind11 please refer to [pybind11.readthedocs.io](https://pybind11.readthedocs.io/en/latest/)

## Example
A simple example about how to wrap OpenVINO API in Python will be shown here.
The example API is "[get_versions](https://github.com/openvinotoolkit/openvino/blob/22398ac9cd6c945127ff8732dba7208a8ffe686d/src/inference/include/openvino/runtime/core.hpp#L69)": 
   ```cpp
     * @brief Returns device plugins version information.
     * Device name can be complex and identify multiple devices at once like `HETERO:CPU,GPU`;
     * in this case, std::map contains multiple entries, each per device.
     *
     * @param device_name Device name to identify a plugin.
     * @return A vector of versions.
    std::map<std::string, Version> get_versions(const std::string& device_name) const;
   ```
