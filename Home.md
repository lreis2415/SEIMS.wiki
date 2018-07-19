## 1. Introduction of SEIMS
SEIMS (Short for Spatially Explicit Integrated Modeling System) 模型是以栅格为基本模拟单元、能体现水流空间运动的分布式流域过程建模框架，采用模块化方式进行模型构建，计算方式上采用消息传递（MPI）和共享内存（OpenMP）实现子流域-基本单元的双层并行计算，数据管理使用MongoDB数据库。

现有模块在借鉴SWAT、Wetspa、LISEM、CASC2D、DHSVM和流溪河模型等多个模型基础上，涵盖了水文、侵蚀、作物生长、养分循环等流域过程。

SEIMS模型可通过常用的支持C++11规范的C++编译器（如MSVC-2010+、GCC-4.6+、Intel C++ 12+）编译成32位或64位程序，支持主流操作系统（如Windows、Linux、macOS），master主分支在多个平台下的编译状态：

[![Build status](https://ci.appveyor.com/api/projects/status/i3mxjy0wjgphcyu1/branch/master?svg=true)](https://ci.appveyor.com/project/lreis-2415/seims/branch/master) [![Build Status](http://badges.herokuapp.com/travis/lreis2415/SEIMS?branch=master&env=BUILD_NAME=linux_gcc48&label=linux_gcc48)](https://travis-ci.org/lreis2415/SEIMS) 

目前，模型仍在持续开发、完善中，我们欢迎任何建议和反馈（通过issue、push request或email等方式）。

## 2. For developers

流域过程模型涉及多个子过程，各子过程之间通常有发生的先后顺序，也有同时发生的现象。如何在程序中对这些地理过程进行模块化划分及组合，需要我们对模型的整体结构、地理过程有一个宏观的把握。

因此，希望参与模型开发的同学能够整体了解SEIMS的基本架构，在分析解决问题过程中，能够从
>数据准备——预处理——输入——运算——输出

这个整体流程的角度去思考。


### 2.1. 知识储备

+ 2.1.1. [Git简明操作](Git-guidance)
+ 2.1.2. [Python环境搭建](https://zhulj.net/python/2016/03/18/Python-Env-For-GISer.html)及语法学习
+ 2.1.3. C++语法学习
+ 2.1.4. 代码规范，可学习[Google Code Style](https://github.com/google/styleguide)

### 2.2. 建议步骤

+ 2.2.1. 详细学习[Git简明操作教程](Git-guidance)，重点掌握**冲突管理**和**Git分支管理**；
+ 2.2.2. 根据实际情况选择对应操作系统对SEIMS进行编译、安装，只需编译OpenMP版本即可，[Windows](Windows)、[Linux](Linux)、[macOS](macOS)；
+ 2.2.3. 学习[SEIMS模型所需准备数据](Data-preparation)，[配置预处理程序](Construct-python-env)，并成功实现[数据预处理](Data-preprocess)（即顺利构建MongoDB数据库）；
+ 2.2.4. 按照[示例数据](Dianbu)，[配置并运行SEIMS](Executation-and-calibration)，得到结果；
+ 2.2.5. 接下来就可以自己搭建SEIMS开发环境，[以Visual Studio和PyCharm为例](Develop-environment)，并[阅读开发规范](Coding-protocol)；
+ 2.2.6. 配合现有模块及[SEIMS开发文档](https://lreis2415.github.io/SEIMS/)，学习SEIMS结构，尤其是数据组织方式、模型运行流程等；
+ 2.2.7. 根据[模块开发Demo](Module-demo)，熟悉模块、函数、变量的命名及[名词缩写规范](Global-abbreviation)，完整敲一遍代码，并编译、运行、调试；
+ 2.2.8. 根据[现有模块开发状态](Module-in-development)，结合需要，进行现有模块测试、增加新模块等，**请注意**这些工作都是在自定义分支下进行的，如`moduletest_musk`；
+ 2.2.9. 根据示例数据（或补充数据）进行模块测试，确定代码无误后，合并分支至`dev`，并新建`issue`供模型开发组讨论。

### 3. Publications

#### 3.1 Thesis

+ 高会然, 2017. 坡位功能特征指导下的 BMPs 空间配置方法. 地理科学与资源研究所,中国科学院大学, 北京. (硕士)
+ 谢军, 2015. 福建红壤区流域水土流失治理措施的情景分析--以朱溪河小流域为例. 福州大学, 福州. (硕士)
+ 吴辉, 2014. 流域最佳管理措施空间配置优化研究. 地理科学与资源研究所,中国科学院大学, 北京. (博士)
+ 刘军志, 2013. 分布式水文模型的子流域-基本单元双层并行计算方法. 地理科学与资源研究所, 中国科学院大学, 北京. (博士)

#### 3.2 Peer-reviewed journal papers

##### 3.2.1 Modeling framework related (建模框架相关)

+ Liu, J.-Z, Zhu, A.-X., Qin, C.-Z., Wu, H., Jiang, J.-C, 2016. [A two-level parallelization method for distributed hydrological models](http://dx.doi.org/10.1016/j.envsoft.2016.02.032). Environmental Modelling & Software 80, 175-184.
+ Liu, J.-Z, Zhu, A.-X., Liu, Y.-B, Zhu, T.-X, Qin, C.-Z., 2014. [A layered approach to parallel computing for spatially distributed hydrological modeling](http://dx.doi.org/10.1016/j.envsoft.2013.10.005). Environmental Modelling & Software 51, 221-227.
+ Liu, J., Zhu, A.-X., Qin, C.-Z., 2013. [Estimation of theoretical maximum speedup ratio for parallel computing of grid-based distributed hydrological models](https://doi.org/10.1016/j.cageo.2013.04.030). Computers & Geosciences 60, 58–62.
+ 江净超, 余洁, 秦承志, 刘军志, 李润奎, 朱良君, 朱阿兴, 2017. [知识驱动下的水文模型参数智能化设置方法](https://doi.org/10.13203/j.whugis20150044). 武汉大学学报(信息科学版) 42(4), 525–530.
+ 刘军志, 朱阿兴, 刘永波, 秦承志, 陈腊娇, 吴辉, 杨琳, 2013. [基于栅格分层的逐栅格汇流算法并行化研究](http://www.cnki.net/kcms/detail/detail.aspx?dbcode=CJFD&filename=GFKJ201301023&dbname=CJFD2013&uid=WEEvREcwSlJHSldRa1FhcEE0NXdnZ3lnczMwU2hwUHdrU0I0MkQzNUsyUT0=$9A4hF_YAuvQ5obgVAqNKPCYcEjKensW4ggI8Fm4gTkoUKaID8j8gFw!!). 国防科技大学学报 35(1), 123-129.

##### 3.2.2 BMPs scenario analysis (流域最佳管理措施[BMPs]情景分析)

+ Qin, C.-Z., Gao, H.-R., Zhu, L.-J.*, Zhu, A.-X., Liu, J.-Z., Wu, H., 2018. Spatial optimization of watershed best management practices based on slope position units. Journal of Soil and Water Conservation (in press).
+ 高会然, 秦承志*, 朱良君, 朱阿兴, 刘军志, 吴辉, 2018. [以坡位为空间配置单元的流域管理措施情景优化方法](http://kns.cnki.net/KCMS/detail/detail.aspx?dbcode=CJFQ&dbname=CJFDTEMP&filename=DQXX201806010&v=MDk2MjV4WVM3RGgxVDNxVHJXTTFGckNVUkxLZllPZG1GeXpoVUx2TUlUelRkckc0SDluTXFZOUVaSVI4ZVgxTHU=). 地球信息科学学报 20(6), 781–790.
+ Wu, H., Zhu, A.-X., Liu, J.-Z., Liu, Y.-B., Jiang, J.-C., 2018. [Best Management Practices Optimization at Watershed Scale: Incorporating Spatial Topology among Fields](https://doi.org/10.1007/s11269-017-1801-8). Water Resource Management 32, 155–177. 
+ 吴辉, 刘永波, 秦承志, 刘军志, 江净超, 朱阿兴, 2016. [流域最佳管理措施情景优化算法的并行化](https://doi.org/10.13203/j.whugis20140048.html). 武汉大学学报(信息科学版). 41(2): 202–207.
+ Wu, H., Liu, Y.-B., Liu, J.-Z., Zhu, A.-X., 2014. [Representation of Agricultural Best Management Practices in a Fully Distributed Hydrologic Model: A Case Study in the Luoyugou Watershed](https://doi.org/10.5814/j.issn.1674-764X.2014.02.011). Journal of Resources and Ecology 5(2), 179–184.
+ 朱阿兴, 陈腊娇, 秦承志, 王平, 刘军志, 李润奎, 蔡强国, 2012. [水土流失治理新范式: 基于流域过程模拟和情景分析的方法](https://doi.org/10.13287/j.1001-9332.2012.0217). 应用生态学报 23(7), 1883–1890.

##### 3.2.3 Reviews of watershed modeling and scenario analysis (流域过程模拟与情景分析相关综述)

+ 高会然, 沈琳, 刘军志, 朱阿兴, 秦承志, 朱良君, 2017. [中国南方丘陵区非点源污染过程模拟研究进展](https://doi.org/10.3724/SP.J.1047.2017.01080). 地球信息科学学报 19(8), 1080–1088. 
+ 刘军志, 朱阿兴, 秦承志, 江净超, 朱良君, 沈琳, 2015. [论地理规律对流域过程模拟并行计算的指导作用](https://doi.org/10.3724/SP.J.1047.2015.00506). 地球信息科学学报 17(5), 506–514.
+ 吴辉, 刘永波, 朱阿兴, 杨典华, 刘军志, 2013. [流域最佳管理措施空间配置优化研究进展](https://doi.org/10.11820/dlkxjz.2013.04.009). 地理科学进展 32(4), 570–579.
+ 陈腊娇, 朱阿兴, 秦承志, 李润奎, 刘京, 刘军志, 2011. [流域生态水文模型研究进展](http://kns.cnki.net/KCMS/detail/detail.aspx?dbcode=CJFQ&dbname=CJFD2011&filename=DLKJ201105005&uid=WEEvREcwSlJHSldRa1FhcEE0RVZxbjU5ckNyLy9zcTkxRXZEdW00Yy82Yz0=$9A4hF_YAuvQ5obgVAqNKPCYcEjKensW4ggI8Fm4gTkoUKaID8j8gFw!!&v=MzI1MzhSOGVYMUx1eFlTN0RoMVQzcVRyV00xRnJDVVJMS2ZaZVpvRnl2blc3dkJJU0hBWkxHNEg5RE1xbzlGWVk=). 地理科学进展 30(5), 535–544.
