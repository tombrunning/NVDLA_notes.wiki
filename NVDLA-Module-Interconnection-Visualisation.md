# Pipeline stages in NVDLA
* CDMA (convolution DMA)
* CBUF (convolution buffer)
* CSC (convolution sequence controller)
* CMAC (convolution MAC array)
* CACC (convolution accumulator)
* SDP (single data processor)
* SDP_RDMA (single data processor, read DMA)
* PDP (planar data processor)
* PDP_RDMA (planar data processor, read DMA)
* CDP (channel data processor)
* CDP_RDMA (channel data processor, read DMA)
* BDMA (bridge DMA)
* RUBIK (reshape engine)

## 1. System-level modules:
[Global Interfaces](http://nvdla.org/hwarch.html#external-interfaces)

## 2. NV_nvdla top-level module:
￼￼![](https://github.com/tombrunning/NVDLA_notes/blob/master/note_images/NV_nvdla.png)

## 3. nvdla_core
3.1 csb_master and its clients
![](https://github.com/tombrunning/NVDLA_notes/blob/master/note_images/NV_nvdla_core.png)

## 3.2 mcif/cvif and its clients
![](https://github.com/tombrunning/NVDLA_notes/blob/master/note_images/mcif_clients.png)

## 3.3 glb and its clients
![](https://github.com/tombrunning/NVDLA_notes/blob/master/note_images/glb_clients.png)

## 3.4 Miscellaneous inter-module connections
![](https://github.com/tombrunning/NVDLA_notes/blob/master/note_images/misc_module_interconnects.png)