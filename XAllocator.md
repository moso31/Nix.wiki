# 简介

Nix将DX资源/描述符相关的内存分配过程整合到了一个统一的库中，这就是XAllocator。

这里会大概讲一下XAllocator的主要构成，以及在Nix中的具体使用方法。

## 主要构成

XAllocator目前构建了三个分配器：
* CommittedBufferAllocator
* PlacedBufferAllocator
* DescriptorAllocator

以及一个资源上传系统：
* UploadSystem

### CommittedBufferAllocator
基于伙伴内存设计的内存分配器。用于在DX12中创建CBuffer