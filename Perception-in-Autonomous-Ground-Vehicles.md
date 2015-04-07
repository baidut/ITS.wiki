
地面自动驾驶车感知技术综述
Electronics, Computers and Artificial Intelligence (ECAI), 2013 International Conference on
27-29 June 2013 【中国计算机学会推荐国际学术会议（人工智能与模式识别）B类会议】

摘要 - 感知技术是地面自主车辆（autonomous ground vehicles-AGV）中最重要的系统之一， 本文综述了其目前的方法、挑战、目标、结构和趋势 。通过过去的五年中各文献展示的实施方案可以看出这项技术的演变，并确定未来研究中的主要领域。

关键词：地面自主车辆，控制系统，感知，感知算法，目标检测，跟踪，分类

#I.引言#
最近几年，地面自主车辆、无人驾驶汽车领域出现了大量的研究。如今，大学以及企业开发的原型（无人车）已经出现[1 - 4](#reference)。同时，这些（无人）车辆对社会的影响等项目相关的研究、讨论都开始活跃起来[5,6](#reference)。对于这类车辆的研发的技术挑战是非常大的，目前的原型车距离量产（mass production）阶段要求的成熟度和鲁棒性水平还有很大的差距。
当然，AGV的发展离不开其他自主机器人的发展，这些机器人针对不同的应用，一些设计用于在不同的环境中移动，如潜水或飞行[7]。其中，由国防高级研究计划局举办的挑战 - DARPA极大促进了AGV相关研究.DARPA组织了多届自主驾驶汽车挑战：前两届（2004年，2005年）在沙漠地区，而第三届（2007年）是在城市环境[4,8,9](#reference)。许多AGV原型车得以开发来参与这项挑战。此后，为了改善参赛车所用的算法的性能和鲁棒性，相关研究一直继续着。一些公司也开始投入相关研究[10,11](#reference)，有的公司甚至设想在不久的将来发布第一款商用的自主汽车（功能有限）[10](#reference)。
尽管对于包括AGV在内的所有的自主机器人来说控制系统的工作原理都是相似的，但其面临的具体的挑战差别很大[1,2,12](#reference)。因此，对于AGV来说，速度可以达到较高值（类似于普通汽车）、环境可以很非结构化，如极端复杂和频繁变化的情形（此处需要纠正翻译）。通常情况下，城市交通是非结构化环境中的最高水平，那里有许多十字路口、人行横道、交通标志、朝不同方向行使者的其他车辆、变换车道、方向或速度，以及停放的车辆，正准备行驶的车辆，临近交叉口的行人等等。
从DARPA挑战的历史也可以看出AGV的发展：车辆运行环境已经从结构化环境（特定类型的沙漠地区）发展走向高度非结构化的环境（复杂的城市交通）。
图1[12](#reference)中为AGV（和一般自主机器人）的体系结构的主要子系统的总体框图。传感器为感知子系统提供待处理的数据，经过处理提取有用的信息，并直接输入到规划和控制子系统中，产生作用于执行机构的相关指令。每个模块的复杂性取决于所采用的具体算法。
如[12](#reference)中所讨论的，AGV（对比一般自主机器人的）特别之处在于环境传感器能够检测周围物体，以其距离、速度。常用的环境感知传感器有：激光雷达（光探测和测距）传感器，摄像机和雷达，偶尔也会用到其它类型的传感器，如超声波（US）传感器和接触传感器。

【Fig1. 自主机器人控制系统架构总体框图】

参考文献[12](#reference)对AGV中使用的传感器以及其演化趋势进行了概述。论文得出了一个有趣的结论：这些传感器通常是互补的，因此把从不同的传感器采集到的车辆数据融合起来可以提供更好的结果。事实上，也有不同的传感器集成到一个系统（例如照相机和激光雷达）的发展趋势。另外，值得一提的是，越来越多的量产车使用了这些传感器，如用于自主紧急制动系统（AEB），这一事实刺激了传感器性能和鲁棒性的不断革新。因此，一些设计用于AGV的感知和控制算法将来也可用于驾驶辅助系统。另一个有趣的现象是AGV原型车中使用的传感器单元的总个数有明显减少的趋势，这大概是感知算法的优化和更优的感知模块架构设计使然。

#II. 感知子系统的目标和架构#

##A. 感知技术的目标 ##

感知子系统处理由各种传感器获得的信息，以确定运动计划和控制子系统所需的参数。这些参数包括道路坐标，障碍物的位置和障碍物的速度，人行横道位置，车道标记的位置等。实际上，感知子系统确切的输出还取决于AGV所导航的环境类型。如表1所示，输出的环境越非结构化，输出的个数（和复杂度）越高。

【表1 不同类型环境下感知子系统的输出】

例如，在（高度非结构化的）城市交通，感知子系统非常复杂，需要检测不同类型的对象，并将它们分类，同时跟踪它们，并预测其将来位置。当然，一个完全可操作的AGV应当能够在包括城市在内的大多数环境中进行导航，因此它需要确定所有的参数。

正如后文将提到的，由于感知所需的算法的复杂性，许多论文都仅仅在感知子系统的一个有限的部分讨论实验和结果。此外，有仅用于特定环境（例如，越野，高速公路）下导航，或为特定类型的导航（例如，车辆跟随器）而设计的AGV原型车，因此，（这些情况下）对于感知的要求有所降低。

##B. 感知子系统的通用架构##

感知子系统一般包括三个主要模块：检测，分类和跟踪。检测是第一步，它负责从传感器提供的环境数据中分离出不同的对象。对于摄像头或激光雷达这类传感器，该数据是包含该传感器覆盖的区域中的每个点的矩阵。点的数目取决于传感器的分辨率，对摄像头来说是1M的范围内的每帧图像，对3D激光雷达[13](#reference) 来说为1M每秒(此处需要改进翻译)。分类负责识别所检测的对象并归为某个类别（如汽车，行人等），而跟踪负责给定的物体从一个数据集到另一个数据集的位置的变化。跟踪是对于确定目标的速度、以及预测其未来的运动[14](#reference)是非常有用的。除了检测结果，跟踪和分类往往相互提供数据。感知子系统的示意图如图2。

【图2 感知子系统架构】

在文献中提出的许多实现方式中，存在几个具体的方面。例如，为了限制感知所需的总时间，几个任务通过独立的子系统并行完成。比如说通过专用传感器（平面激光雷达或摄像头）完成的车道标志检测，或者基于一个独立的摄像头的专用子系统进行的交通标志识别[3,15]](#reference)。同样，雷达用于检测快速移动的汽车，特别是在城市之外环境下。

#III. 无人车环境感知主要算法##

本节介绍AGV中用于目标检测、分类和跟踪的主要算法的细节。
AGV中用于感知算法的数据来源，主要是摄像头或3G（3D?）激光雷达。这两种情况源数据都是以矩阵的形式，每个点是包含多个数据的结构体。正因为如此，用于感知的算法通常是相似的（至少原则上相似？）。在对算法描述时，我们将使用术语_图像（image）_来描述摄像头或激光雷达的输出矩阵。

##A. 检测算法##

检测的目标是在图像帧中分理出其中存在的对象。目标检测有很多（several）方法，如背景相减（background subtraction不是背景去除）和分割。背景相减的基本思想是根据消除图象背景找到目标。当帧与帧之间的背景相对固定时，这种方法可以有效地识别移动的物体。在这种情况下，图像中的差异来自于移动的物体。分割法分离图像中具有“类似”点的区域。因此，分割算法使用相似的某一定量。分割算法之一是均值偏移聚类（mean-shift clustering）。它从大量的潜在聚类中心开始散步到整个图像。在每一个步骤中，新的中心移动到包含基于旧的中心构成的椭圆内的数据的平均值。由旧的和新的群集中心定义的矢量称为均值偏移矢量。该算法被重复，直到所有的中心保持固定。在此过程中，多个潜在的聚类中心可以合并（算法描述需要修改）。

##B. 跟踪算法##

跟踪可以理解为在不同的图像帧中那些由点表征的已检测到对象的对应关系（的挖掘）[14](#reference)。针对跟踪问题也有很多解决方案[14](#reference)，其中最广泛使用的是卡尔曼滤波器(Kalman filter)。卡尔曼滤波器的基本结构源于直线检测器，但增益矩阵（卡尔曼增益）由计算Riccati方程的解得到，同时还要考虑噪声和其协方差[14](#reference)。卡尔曼滤波器的状态变量具有高斯分布。对于其他类型的分布，可以使用颗粒过滤器[14](#reference)。

##C. 分类算法##

支持向量机（SVM）是一个非概率二元分类器。使用一组训练数据时，它决定某个确定对象属于两个可能的类的哪一个。因为它是一个二元分类器，对于具有两个以上的可能的类时需要运行多次。基本上，它开始从一组的尺寸L训练矢量（XI，YI），并根据它的单位计算α我系数（通过解一个二次问题[16]），和（尺寸NS）支持向量S被由下式给出在（X，Y）对应于αI> 0谨此的瓦特和b值可以计算元素：【此段先检索相关资料再做翻译】

【公式】

最后，对于输入向量X'的分类由下面的式子给出：

【公式】

前面介绍的都是线性问题，SVM也可以通过所谓的（kernel
trick ）[16](#reference)应用到非线性问题中。

改进框架是通过一组多个简单的分类器（弱分类器）组合成为一个单个的、准确的分类器（强分类器）的方法，例如Ada Boost，柔和（ Gentle）Boost以及联合（Joint） Boost。弱分类器通过各种方法组合起来。例如，Ada Boost中弱分类器是迭代地构造的，对训练数据使用不同的加权因子，这些因子是基于对由前面的分类器得到的误差计算的。对每个分类m计算其贡献，这是获得新权重的一个重要参数：

其中errm是分类器的错误器，对新输入的向量x'，基于各个弱分类器最终得到强分类器：

【公式】

所有这些算法都属于机器学习算法，需要用作训练的数据集。训练数据由大量对象的特点和相关输出（分类标签）的组合（pair）。对于分类算法所使用的特征描述的一个常见的参数是HOG（histogram of oriented gradients 梯度直方图）[17](#reference)。

#IV. AGV感知算法实现综述#

本节我们将综述一下针对不同AGV原型车的感知算法的几种实现[3,4,18-29](#reference)。本综述依据2008年到2012年间论文中提到的算法的描述和它们的实验结果。因此，这里既包括那些参与过DARPA城市挑战赛（2007年）的原型车，也包括在此之后进行的研究活动的成果。后者是AGV原型车的完整实现、或者用于测试和验证新的感知算法的部分实现。
表2为我们总结的各种相关研究中所用的检测、跟踪和分类算法，以及所报告的结果（如果有的话）。在结果中，我们考量了分类精度，
即各类别正确地识别的对象与该类别中所识别的对象的总数的比例：

p = NCIO/NIO,

以及分类召回率（ classification recall rate），即每个类别正确识别的对象与该类别的对象的总数的比例：

r = NCIO/ NO, NO = NIO – NNIO. 

【表2 AGV感知算法的实现细节总结】

因此，精度总是高于（或等于）召回，仅当未识别的对象的数量（NNIO）为零时两者相等。换言之，每个类别确定的对象的总数（NIO）等于实际这些对象（NO）的数目。例如，如果在某一时刻传感器接收的数据中有10个不同的对象（6辆汽车，3个行人，1个其他物体），感知算法识别到了4辆汽车（其中3辆识别正确，另一辆实际上是一个不同的对象被错误地确定为车），那么精度将是3/4、召回率将是3/6。
实时性对AGV感知（控制）算法来说很关键，因此我们还考察了
计算结果所需的时间信息。另外，我们还考察了AGV操作的速度，这取决于包括总计算耗时在内的多个因素。

在该表中可以看出，只有少数原型车实现了多类对象的检测、跟踪和分类。在多数情况下，仅执行检测和跟踪或分类中的一个，甚至还有一个将障碍物从道路中分离出来的简单分类方式。此外，有的集中于实现车辆的实时功能（在精度和计算时间之间折衷），而有的则提出并测试了一些仍需要优化（以及可能的简化，从而影响它们的性能）才能达到实时性的新的算法。尽管差异很多，这些方案有一个共同点：都在跟踪算法中使用到了（扩展或线性）卡尔曼滤波器（在执行跟踪的所有方案中都涉及了），而支持向量机是普遍使用的分类方法（涉及多对象分类的4个解决方案中有3个），特别的是，文献2采用了HOG作为生成特征向量（描述向量）的主要方法。


Talos[4](#reference)是在（2007年）DARPA城市挑战赛的参赛原型车，它的感知系统由多个CPU协作完成，分以下部分：车道检测（基于摄像头和数字地图），快速车辆检测器（基于雷达），障碍检测器（基于激光雷达,LIDAR）和危险检测器（基于激光雷达,LIDAR），其中危险检测器用于检测道路上的颠簸和坑。车道检测模块采用匹配滤波器来确定车道的方向、随机样本一致算法（random sample consensus algorithm,RANSAC）来选择车道中心线。障碍物检测和跟踪模块囊括了来自12个平面的和1个3维的激光雷达的数据。首先，地平面的识别从在找出同一平面上的点开始，接着根据其建立非参数地面模型，基于可接受的最大道路斜坡参数排除那些不正确的候选平面（如汽车顶部平面）。基于对地平面的先验知识，那些在地平面上面的区域被认为是障碍物点，这些区域产生的镭射器数据最小。聚类算法将相邻障碍物点的数据组合，得到一个障碍物。为了跟踪障碍物，来自新数据帧的障碍物基于考察新、旧数据帧障碍物间重叠区域的投票策略与以往的障碍物关联起来。障碍物速度估计采用了卡尔曼滤波器，从而将静止(stationary)、慢速和快速移动的障碍物分离开来。如前所述，这种方法基于相对简单的，但稳定(robust)的算法，它考虑到用于感知和控制系统实现的实时性以实时（最大车速为40公里/小时）。【allow for 考虑到; 体谅;允许有; 留出】

在[13](#reference)中描述了一个更复杂的感知子系统，主要关注了多种对象的分类。该算法由斯坦福车道收集数据库测试验证，但是它是实时的，在道路上只有障碍物时，它可以实时工作于一个8核的计算机上。检测是通过使用连接组件算法（connected components algorithm）进行分割、洪水填充算法（flood fill algorithm）进行聚类完成的。跟踪模块使用了卡尔曼滤波器，其中数据关联是基于距离实现的。
【boost可能是锐化的意思，查名词表】【version为转换之意思，不是版本】
分类是基于boosting的方法，使用了两次，对于两个分类器：一个分段的和一个整体的跟踪分类器。boosting采用了Gentle Boost的版本。用于track classifier的描述参数包括速度和物体（相对于轨道形心）的加速度，而分段分类器的描述参数包括HOG【此处涉及很多专业名词，待改进翻译】。最后这两个分类器被组合成一个单一的采用不同转换的离散贝叶斯滤波器的分类器。这些转换考虑了对数为奇数的分段和整体的分类器。正如原文所示，*增强分立贝叶斯过滤器(augmented discrete Bayes filter,ADBF)*获得了最好的结果。综合考虑到所有三类对象（汽车，行人和自行车）的精度达到了97.5％，而仅采用分段分类器只达到了93.0％的精度[13]。
同样可以从表II总结的数据看出，通常意义上说，在多个类的对象进行良好精度的分类的目的驱动下，过去几年的实现方法增加了算法的复杂性。增加的复杂性使得实时性成为一个挑战，即便使用多个处理器时也是如此。事实上，在很多我翻阅的论文中，研究主要集中在算法的精度的提高上，而实施和复杂度优化都作为后续工作而遗留着。

#V. 结论#

在本文中，我们综述了AGV中使用的感知算法，主要关注了对象/障碍物探测，跟踪和分类算法。留给这些算法的挑战是非常艰巨的，因为事实上在AGV导航的环境 - 诸如在城市交通的情况下 - 这是非常非结构化的，算法必须迅速执行，以便满足高速的导航中高精度和鲁棒性的要求。为实现精度和鲁棒性的要求，测试了很多的算法，而它们的复杂性呈现增长的趋势。而在某些情况下，精度要求可能是95％以上，因此为了
增加鲁棒性、对所有交通场景和天气条件保持非常高的精度、同时缩短执行时间，未来还有较大空间去研究。另一个尚未解决的问题是检测、分类和预测在交叉路口将进入路段的行人、骑车和汽车的移动。此外，考虑到传感器进化的趋势[12](#reference)，我们可以预见，在未来，摄像头和激光雷达更多的时候将会被一起使用（互补），并且在AGV成为产品之前，我们很有可能将看到许多感知算法将在量产车的驾驶辅助系统中使用，如AEB。

【allow翻译成满足，而不是允许，can可能，可以】

<a name='reference'></a>
#参考文献#

[1] T. C. Folsom, “Energy and autonomous urban land vehicles“, IEEE
Technology and Society Magazine, pp. 28-38, summer 2012
[2] T. Luettel, M. Himmelshach, H-J Wuensche, “Autonomous Ground
Vehicles - Concepts and a path to the future“, Proceedings of the IEEE,
Centennial Issue, May 2012
[3] N. Suganuma and T. Uozumi, “Development of an autonomous vehicle -
System overview of test ride vehicle in the Tokyo Motor Show 2011“,
Proceedings of the SICE Annual Conf., pp. 215-218, Japan, Aug. 2012
[4] J. Leonard, J. How, S. Teller et al., “A perception-driven autonomous
urban vehicle“, Journal of Field Robotics, Special Issue: Special Issue
on the 2007 DARPA Urban Challenge, Part III, Vol. 25, Issue 10, pp.
727–774, Oct. 2008
[5] S.A. Beiker, “Legal aspects of autonomous driving“, Santa Clara Law
Review 1145, Vol. 52, No. 4, pp. 1145-1156, 2012
[6] KPMG llp & CAR (Center for Automotive Research): “Self-driving
cars: The next revolution”, On-line Report,
https://www.kpmg.com/US/en/IssuesAndInsights/ArticlesPublications/D
ocuments/self-driving-cars-next-revolution.pdf, 2012
[7] E. Guizzo, T. Deyle, “Robotics trends for 2012“, IEEE Robotics and
Automation Magazine, pp. 119-123, 2012
[8] L.B. Cremean, T.B. Foote et al., “Alice: An information-rich
autonomous vehicle for high-speed desert navigation“, Journal of Field
Robotics, Special Issue: Special Issue on the DARPA Grand Challenge,
Part 2, Vol. 23, Issue 9, pp. 777–810, Sept. 2006
[9] C. Rouff, M. Hinchey, “Experience from the DARPA urban challenge“,
ISBN 978-0-85729771-6, Springer-Verlag London Ltd., 2012
[10] D. Bigman, “Driverless Cars Coming To Showrooms By 2020”, Says
Nissan CEO Carlos Ghosn, Forbes On-line,
http://www.forbes.com/sites/danbigman/2013/01/14/driverless-carscoming-to-showrooms-by-2020-says-nissan-ceo-carlos-ghosn/,
Jan.
2013
[11] E. Guizo, “How Google self driving cars work,
http://spectrum.ieee.org/automaton/robotics/artificial-intelligence/howgoogle-self-driving-car-works,
Oct. 2011
[12] C. Ilas, "Electronic Sensing Technologies for Autonomous Ground
Vehicles: A Review ", in print, ATEE 2013.
[13] A. Teichman, J. Levinson and S. Thrun, “Towards 3D object
recognition via classification of arbitrary object tracks”, IEEE Intl. Conf.
on Robotics and Automation (ICRA), pp. 4034 - 4041, May 2011
[14] A. Yilmaz, O. Javed and M. Shah, “Object tracking: A survey”, ACM
Computing Surveys, Vol. 38, No. 4, Article 13, Dec. 2006
[15] A. Moegelmose, M.Manubhai Trivedi, T. B. Moeslund, “Vision-Based
Traffic Sign Detection and Analysis for Intelligent Driver Assistance
Systems: Perspectives and Survey”, IEEE Transactions on Intelligent
Transportation Systems, vol. 13, no 4, Dec. 2012, pp. 1484-1497
[16] T. Fletcher, "Support Vector Machines Explained", Tutorial Paper,
2009, on-line http://sutikno.blog.undip.ac.id
[17] N. Dalal and B. Triggs, “Histograms of oriented gradients for human
detection”, Intl. Conf. on Computer Vision & Pattern Recognition
(CVPR '05) Vol. 1, pp. 886--893, 2005
[18] M. Himmelsbach, A. Müller, T. Lüttel, and H.J. Wünsche, "Lidar-based
3d object perception", In Proceedings of 1st International Workshop on
Cognition for Technical Systems, 2008
[19] J. Choi, J. Lee, D. Kim, G. Soprani, P. Cerri, “Environment-detectionand-mapping
algorithm for autonomous driving in rural or off-road
environment“, IEEE TRANSACTIONS ON INTELLIGENT
TRANSPORTATION SYSTEMS, Vol. 13, No. 2, pp. 974-982, June 2012
[20] A. Ess, K. Schindler, B. Leibe, and L. Van Gool, "Object detection and
tracking for autonomous navigation in dynamic environments", The
International Journal of Robotics Research, 29(14), pp. 1707-1725,
2010
[21] D.Z. Wang, I. Posner, and P. Newman, "What could move? Finding
cars, pedestrians and bicyclists in 3D laser data", In Robotics and
Automation (ICRA), 2012 IEEE International Conference on, pp. 4038-
4044. IEEE..
[22] N. Chakraborty and R. S. Patel, “Intelligent agents and autonomous cars
: A case study”, Intl. Journal of Engineering Research & Technology
(IJERT) Vol. 2 Issue 1, pp.1-7, Jan. 2013
[23] B. A. Esteves, P. T. Megda and M. Becker, “Autonomous embedded
navigation system-detection, classification and trajectory prediction of
obstacles in urban environments based on laser sensor data and Kalman
filter”, ABCM Symposium Series in Mechatronics, vol. 5, pp. 1032-
1041, 2012
[24] L. Chen, Q. Li; M. Li, L. Zhang and Q. Mao, “Design of a multi-sensor
cooperation travel environment perception system for autonomous
vehicle”, Open Access Sensors, Vol. 12,pp. 12386-12404, 2012
[25] R. Dominguez, E. Onieva et al., “LIDAR based perception solution for
autonomous vehicles“, Proceedings of 11th Intl. Conf. on Intelligent
Systems Design and Applications, pp. 790-795, Spain, Nov. 2011
[26] C.Fernandez, M Gavilan et al., “Free space and speed humps detection
using Lidar and vision for urban autonomous navigation“, Proceedings
of Intelligent Vehicles Symposium, pp. 698-703, Spain, 2012
[27] C. Urmson, C. Baker et. al., “Autonomous driving in traffic: Boss and
the urban challenge“, Artificial Intelligence (AI) Magazine, Vol 30, No
2, pp. 17-29, 2012
[28] M. Luber, K. O. Arras and C. Plagemann, W. Burgard, “Classifying
dynamic objects. An unsupervised learning approach”, Autonomous
Robots, Vol. 26, Issue 2-3, pp. 141-151, April 2009
[29] L. Spinello, R. Triebel and R. Siegwar, “Multiclass multimodal
detection and tracking in urban environments “,The Intl. Journal of
Robotics Research , vol. 29, no. 12, pp. 1498-1515, Oct. 2010 
