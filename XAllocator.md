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
基于伙伴内存设计的内存分配器。用于在DX12中创建CBuffer。

该分配器是分页+自增的，默认1页。当超过使用页的内存上限将自动分配新页。

每个内存页都是一个巨大的CommittedBuffer（默认参数下是2GB）。

在Nix中，该分配器的作用是管理常量缓冲（CB, ConstantBuffer）、顶点和索引（SB, StructuredBuffer）。
引擎层的实现如下所示：

```C++
class NXAllocatorManager : public NXInstance<NXAllocatorManager>
{
public:
	void Init();

	CommittedBufferAllocator*			GetCBAllocator()			{ return m_pCBAllocator; }
	CommittedBufferAllocator*			GetSBAllocator()			{ return m_pSBAllocator; }
	//....
}
```

### PlacedBufferAllocator
基于伙伴内存设计的内存分配器。用于创建纹理。

### <<<<<施工中 T_T>>>>>