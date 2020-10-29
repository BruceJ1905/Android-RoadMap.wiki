Welcome to the Android-RoadMap wiki!

## 大厂开源库
https://github.com/Tencent

https://github.com/alibaba

https://github.com/didi

https://github.com/meituan


https://github.com/Tencent/MMKV  轻量化键值对存储

## android架构实践
mvp， mvp2， mvp, mvvm, mvrx
命令式，响应式
redux，  flux

## Native - http框架
1. okhttp ： 使用最广的http框架   核心是拦截器串起来的命令模式请求，层层处理request和response。    
2. retrofit  ： 基于okhttp其上的封装库。   借助动态代理技术，进行封装设计的易用网络库。
3. volley  ：  缓存线程；网络线程； 核心是其dispatcher。 适用于简单请求场景。


## Native - ImagLoader框架  
提供图片加载到图片控件或者Bitmap的基础功能实现；封装了图片请求， 解析， 缓存， bitmap管理 等一系列实现细节，对外仅仅暴露出简单的使用接口。
1. fresco ： drawee管道机制和controller， 处理图片上功能比较强大， 支持描边；形状定义；中间态占位等常规app开发所需的基础功能。
2. glide ： 带有生命周期管理的功能。
3. picasso 。 还没用过
4. Imageloader。   早期的图片库， 应用也很广泛，源码很小，仅仅有基础的功能实现。


## 跨平台技术：
优点更新迅速；
缺点渲染依赖网络；并且体验和原生有差距，不过随着技术逐渐完善，渐渐已经可以匹配原生的效率和体验； 调用native-api时（如相机，mic-phone）需要桥接。

1. RN facebook出品。 javascript写页面， 然后分别在ios和android平台使用不同的中间层，用来交互Native， 核心是一个语言翻译，底层实现依然依靠原生
2. weex  阿里出品      没用过。
3. flutter     18年google推出的跨平台框架。   从渲染引擎层面开始，engine层， dart层， 控件层， app层； 更接近于原生的性能。支持与原生混合编译
4. hybrid框架  比较早期的跨平台技术， 比较难用。  没用过。
5. web -js 交互   其实严格来讲不算跨平台技术。   scheme匹配；javaInterface；loadUrl等技术实现h5与native的逻辑交互。


## 组件化技术：
分module技术。 最大的特点就是module依赖隔离。无依赖关系的module间隔离调用，减小耦合。需要解决的是隔离组件间的调用和跳转关系。
这一块比较成熟的有阿里的Arouter。 通过注解处理技术来生成路由表； 按照root--group--node的方式来组织navigation，provider和interceptor。并提供参数自动装配。

##插件化技术：
早些年比较火的概念。 并非google官方提供的技术，而是通过一些策略绕开Android系统级别的检查，达到加载和运行未安装的dex目的。
原理： 实现方案和限制各有不同；  基本会分为dex load ， 资源load， 以及conflict处理等部分。  
方案： DroidPlugin， 360Plugin等等， 阿里的等等。
和普通方案相比会有一些限制：   如task管理；

## 热修复方案
微信tinker   
美团robus 
阿里

## 自定义控件与动画
ViewGroup --  onMeasure  onLayout
View -- onDraw
Animation

## Android 架构architecture
MVC，MVP， MVVM
### jetpack
Room数据库技术；
Hilt依赖注入；
ViewModel &lifecycle
paging；
binding；
### codelib；

## 流式编程技术
RxJava

## Compose

## Kotlin
协程： 优雅的线程切换框架。彻底规避了callback的臃肿写法，直观高效


## 代码质量管理系统
sonarcube  


## 编译打包CI
jenkins
prafana

## 性能  APM
内存；
帧率；
cpu消耗；
crash与ANR
指标监控平台  ： 

  
  


