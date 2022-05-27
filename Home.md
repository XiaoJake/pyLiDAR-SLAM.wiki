本文提出了一个新的实时激光里程计方法，被称为CT-ICP，同时包含了回环检测功能。作者通过使用一种轨迹的弹性公式，考虑帧中数据的连续性和帧间数据的不连续性，以实现对高频运动的更鲁棒的目的。点云配准通过scan-to-map实现，使用稠密点云作为地图，并且通过基于稀疏体素结构的点云存储方式来获得实时的处理速度。同时，实现了一个使用高程图的快速的回环检测方法，来共同构成一个完整的激光SLAM系统。为了测试算法的鲁棒性，作者测试了七个数据集：KITTI, KITTI-raw, KITTI-360, KITTI-CARLA, ParisLuco, Newer College, NCLT. 数据集包含了驾驶和高频运动的场景。CT-ICP使用C++实现，并且开源；回环检测和位姿图优化被集成在了pyLiDAR-SLAM中，也进行了开源。CT-ICP是目前KITTI上有开源代码的算法中排名第一的（总第六），RTE为0.59%，平均运行时间为单核CPU 60ms。

主要工作与贡献
一个新的弹性激光里程计算法，基于帧中连续性和帧间不连续性，并且为scan-to-map的配准
基于存储在稀疏体素结构中的密集点云的局部地图，以获得实时处理速度
在驾驶场景和高频运动场景中对7个数据集进行了大规模的实验
一个与位姿图优化集成在一起的快速回环检测方法

https://mp.weixin.qq.com/s?__biz=MzIxOTczOTM4NA==&mid=2247544567&idx=3&sn=f3a43b05bd66c5e1efdea5ebeab90fec&chksm=97d4cb60a0a342766835e98ada842891e196176c3add38b00733d8a5cc46e3828b1f066627dc&mpshare=1&scene=1&srcid=0520ldaALXIU2zLu4PFUcR05&sharer_sharetime=1653037882904&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.6.6516&platform=win#rd