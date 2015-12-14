This page outlines the planned features for the raspberry pi 2 graphics driver.

Functionality can be broken down into three primary areas which are covered below: graphics, display and power management.

# Graphics 

The driver will be a full DX11 graphic drivers that supports a subset of feature level 9.3 functionality.

## Shader Model

## Render Targets

## Texturing

## Not Supported

The following features will not be supported:
* tiled resources
* conservative rasterization
* rasterizer order views
* min/max filters
* map default buffer
* shader specified stencil reference
* typed unordered access view loads
* geometry shader
* stream out
* compute shader
* hull and domain shaders
* texture resource arrays
* cubemap resource arrays
* BC4/BC5 compression
* BC6h/BC7 compression
* alpha-to-coverage
* 10 bit XR high color format
* logic operations in output merger
* target independent rasterization
* multiple render target with forced sample count of 1
* UAV slots
* unconditional nonpowers-of-2

# Display

# Power Management

