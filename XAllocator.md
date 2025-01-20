# 简介

Nix将DX资源/描述符相关的内存分配过程整合到了一个统一的库中，这就是XAllocator。

这里会大概讲一下XAllocator的主要构成，以及在Nix中的具体使用方法。

## 主要构成：分配器和上传系统

XAllocator目前构建了四个分配器：
* CommittedBufferAllocator
* PlacedBufferAllocator
* DescriptorAllocator<IsVisible = false>
* DescriptorAllocator<IsVisible = true>

以及一个资源上传系统：
* UploadSystem

### CommittedBufferAllocator
基于伙伴内存设计的内存分配器。用于在DX12中创建CBuffer。

该分配器是分页+自增的，页满时若再分配将自动生成新页。

每一页都是一个CommittedBuffer（默认参数下是2GB）。分配内存时，实质上是在CommittedBuffer中取内存块分配。

在Nix，它的作用是管理常量缓冲（CB, ConstantBuffer）、顶点和索引（SB, StructuredBuffer）。如：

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

该分配器是分页+自增的，页满时若再分配将自动生成新页。

（你可能注意到了这两句话和上一节是一样的hhhh= =）是的，在设计思路上，它和上面的CommittedBufferAllocator基本一样。主要的区别是，每一页是一个ID3D12Heap，而不是CommittedBuffer；分配内存时，实质是在这个堆上的指定内存位置，创建一个PlacedResource。

### DescriptorAllocator

描述符分配器。用于创建描述符堆。（注意，它目前是不分页的！）

在DX12中，描述符基于着色器可见性分为Visible和Invisible两种。在Nix中，基于这一特性，DescriptorAllocator<>被模板特化为两个类：

```C++
template<bool IsShaderVisible> 
class DescriptorAllocator;
```

### DescriptorAllocator\<false\> : public DeadListAllocator

用于创建CPU用的描述符堆。`[ap01]`

该描述符堆本质上是一个死亡链表分配器。当分配时，从死亡链表中取出一个索引，然后生成一个描述符。释放时，将对应索引返还给死亡链表。

### DescriptorAllocator\<true\> 

用于创建GPU用的**着色器可见的**描述符堆。`[ap02]`

和`[ap01]`不同，这个不使用死亡链表，但会使用更复杂的分配策略：

这个描述符整体上是一个容器（数组）；但它在容器中又划分两个区域，一个"稳定区"和一个"流动区"。
- 稳定区的描述符一旦构建，永远不会被释放；
- 变化区的描述符则每帧都变化。

Nix目前版本，整个容器（描述符堆）有1000000个描述符。其中：
- 稳定区只有10个描述符（其实真正使用它的，也就只有imgui字体buffer的SRV这一个描述符）
- 而流动区999990个描述符，并且实际上是一个环形容器。

稳定区比较好理解，Nix目前仅用于初始化时和三方库的描述符直接绑定，如imgui的字体buffer的SRV。

流动区相当于一种环形容器，并且要结合DX12的原理和Nix的设计进行理解：

我们知道，在DX12中，需要将CPU描述符映射到GPU描述符，因为命令队列实际使用GPU描述符。问题在于，每帧依赖的GPU描述符并不固定。

最容易相当的方法就是，使用一个巨大的着色器可见堆存储所有GPU描述符虽然在简单需求中可行，却不总是方便的。更进一步的解决方法有很多，比如使用多个GPU描述符堆分类管理，或者使用环形缓冲流动的GPU描述符堆等。

Nix选用了后者。即使用一个环形容器，每帧将需要使用的CPU描述符拷贝到GPU描述符，然后再由命令队列进行提交和渲染。

基于这一设计，渲染类中提供了以下基本接口，用于设置着色器可见堆的稳定区和流动区：
```C++
template<>
class DescriptorAllocator<true>
{
	...
	
	// 在静态区指定索引放GPU描述符，并立即得到GPU描述符
	D3D12_GPU_DESCRIPTOR_HANDLE SetStable(uint32_t stableIndex, const D3D12_CPU_DESCRIPTOR_HANDLE& cpuHandle);

	// 在环形容器中将CPU描述符(cpuHandle)拷贝到GPU描述符。具体位置由环形容器的动态索引决定。注意需要调用Submit()接口才能得到GPU描述符。
	void PushFluid(const D3D12_CPU_DESCRIPTOR_HANDLE& cpuHandle);
	D3D12_GPU_DESCRIPTOR_HANDLE Submit(); 	

	...
}
```		# 简介

Nix将DX资源/描述符相关的内存分配过程整合到了一个统一的库中，这就是XAllocator。

这里会大概讲一下XAllocator的主要构成，以及在Nix中的具体使用方法。

## 主要构成

XAllocator目前构建了四个分配器：
* CommittedBufferAllocator
* PlacedBufferAllocator
* DescriptorAllocator<IsVisible = false>
* DescriptorAllocator<IsVisible = true>

以及一个资源上传系统：
* UploadSystem

### CommittedBufferAllocator
基于伙伴内存设计的内存分配器。用于在DX12中创建CBuffer。

该分配器是分页+自增的，页满时若再分配将自动生成新页。

每一页都是一个CommittedBuffer（默认参数下是2GB）。分配内存时，实质上是在CommittedBuffer中取内存块分配。

在Nix，它的作用是管理常量缓冲（CB, ConstantBuffer）、顶点和索引（SB, StructuredBuffer）。如：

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

该分配器是分页+自增的，页满时若再分配将自动生成新页。

（你可能注意到了这两句话和上一节是一样的hhhh= =）是的，在设计思路上，它和上面的CommittedBufferAllocator基本一样。主要的区别是，每一页是一个ID3D12Heap，而不是CommittedBuffer；分配内存时，实质是在这个堆上的指定内存位置，创建一个PlacedResource。

### DescriptorAllocator

描述符分配器。用于创建描述符堆。（注意，它目前是不分页的！）

在DX12中，描述符基于着色器可见性分为Visible和Invisible两种。在Nix中，基于这一特性，DescriptorAllocator<>被模板特化为两个类：

```C++
template<bool IsShaderVisible> 
class DescriptorAllocator;
```

### DescriptorAllocator\<false\> : public DeadListAllocator

用于创建CPU用的描述符堆。`[ap01]`

该描述符堆本质上是一个死亡链表分配器。当分配时，从死亡链表中取出一个索引，然后生成一个描述符。释放时，将对应索引返还给死亡链表。

### DescriptorAllocator\<true\> 

用于创建GPU用的**着色器可见的**描述符堆。`[ap02]`

和`[ap01]`不同，这个不使用死亡链表，但会使用更复杂的分配策略：

这个描述符整体上是一个容器（数组）；但它在容器中又划分两个区域，一个"稳定区"和一个"流动区"。
- 稳定区的描述符一旦构建，永远不会被释放；
- 变化区的描述符则每帧都变化。

Nix目前版本，整个容器（描述符堆）有1000000个描述符。其中：
- 稳定区只有10个描述符（其实真正使用它的，也就只有imgui字体buffer的SRV这一个描述符）
- 而流动区999990个描述符，并且实际上是一个环形容器。

稳定区比较好理解，Nix目前仅用于初始化时和三方库的描述符直接绑定，如imgui的字体buffer的SRV。

流动区相当于一种环形容器，并且要结合DX12的原理和Nix的设计进行理解：

我们知道，在DX12中，需要将CPU描述符映射到GPU描述符，因为命令队列实际使用GPU描述符。问题在于，每帧依赖的GPU描述符并不固定。

最容易相当的方法就是，使用一个巨大的着色器可见堆存储所有GPU描述符虽然在简单需求中可行，却不总是方便的。更进一步的解决方法有很多，比如使用多个GPU描述符堆分类管理，或者使用环形缓冲流动的GPU描述符堆等。

Nix选用了后者。即使用一个环形容器，每帧将需要使用的CPU描述符拷贝到GPU描述符，然后再由命令队列进行提交和渲染。

基于这一设计，渲染类中提供了以下基本接口，用于设置着色器可见堆的稳定区和流动区：
```C++
template<>
class DescriptorAllocator<true>
{
	...
	
	// 在静态区指定索引放GPU描述符，并立即得到GPU描述符
	D3D12_GPU_DESCRIPTOR_HANDLE SetStable(uint32_t stableIndex, const D3D12_CPU_DESCRIPTOR_HANDLE& cpuHandle);

	// 在环形容器中将CPU描述符(cpuHandle)拷贝到GPU描述符。具体位置由环形容器的动态索引决定。注意需要调用Submit()接口才能得到GPU描述符。
	void PushFluid(const D3D12_CPU_DESCRIPTOR_HANDLE& cpuHandle);
	D3D12_GPU_DESCRIPTOR_HANDLE Submit(); 	

	...
}
```		

## 基本数据结构：伙伴内存

如上所述，XAllocator中部分分配器（CommittedBufferAllocator和PlacedBufferAllocator）的实现高度依赖伙伴内存。

XAllocator专门实现了按页分配的伙伴内存分配器BuddyAllocator。

### 伙伴内存

伙伴内存是一种二叉树分配算法，用于管理内存分配。基本思想是将整个容器和一个完全二叉树的节点一一对应，每个节点对应一个内存块。


