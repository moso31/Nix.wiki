# Nix

## 这是啥

某个普通人写的，没有任何未来设想，纯粹图自己开心的渲染引擎框架。
现阶段暂无法提供完全详细的平台搭建和运行
现阶段支持的最新功能可以移步 [Master 分支](https://github.com/moso31/NIX)

## Build（完全凭自己记忆写的，不一定能行，见谅）

* 最新版本的VS2022，这个是必须的
* 机器上最好是安装了 FBX 2020 的 SDK，不过没有好像也行
* 在 D 盘根目录下新建一个 NixAssets 的文件夹，把资源都放到这里面。
	* 现在还不支持场景加载，先这么凑合下吧

## Compile

* 直接在VS2022编译就行了
* 第一次编译会失败，因为没有在编译路径创建Resource和Shader文件夹。这时需要将 .\Nix\Nix\Resource 和 .\Nix\Nix\Shader copy 到 .\Nix\x64\Debug(Release)\文件夹下
