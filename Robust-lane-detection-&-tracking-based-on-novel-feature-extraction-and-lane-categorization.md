
基于新型特征提取和车道分类的健壮车道检测和跟踪方法
==================================================

[Robust lane detection & tracking based on novel feature extraction and lane categorization][link]

Acoustics, Speech and Signal Processing (ICASSP), 2014 IEEE International Conference on 4-9 May 2014【C类会议】

Umar Ozgunalp 和 Naim Dahnoun
布里斯托大学 电气与电子工程系

<a href='#reference'>查看参考文献</a>

摘要——本论文引入了一个健壮的车道检测和追踪算法，该算法可以应对复杂的场景，并减少阈值变化的影响。在车道特征提取中，我们在*对称局部阈值方法（symmetrical local threshold,SLT）*上进行了扩展，从而改善特征图，并获得方向信息。紧接着在创建Hough累加器时，利用前面得到的方向信息减少了计算复杂度（约60倍），取得了一个更加清晰的累加器。通过在Hough累加器上附加一个掩码来进行左右车道分类，从而降低了计算复杂度和对阈值的敏感度。为了对新的特征图的效果进行量化，我们使用了来自RoMa数据集的地面实况车道标线。对比SLT方法，最优正确正值点
（TP）占全部正值点（P）比率的平均水平由69％提升至86％。从超过10K帧图像中计算出的车道成功检出率为96.2％，充分显示了系统的鲁棒性。

关键字——车道特征提取，车道检测，Hough变换，卡尔曼滤波

#1. 简介#

车道识别是车辆辅助系统的重要元素之一，它在车道偏离警告系统和全自助地面车辆中也是必不可少的的。车道检测算法应当具备鲁棒性，以针对各种各样的实时环境。然而由于环境的改变，某些情况下车道检测很难实施。例如，在光照条件不断变化的情况下，缺乏一致性投射的阴影会显著影响车道检测性能。因此，为了提高性能，已经开发了许多提供更少噪声的特征图的、面向优化阶段的车道特征提取工具。虽然已有很多关于特征提取的文献，但其中绝大多数都没有进行定量的评价。文献[2][reference]对各种特征提取的方法做了对比，作者评估了文献中最常见的特征提取方法，包括边缘检测[3][reference]、top hat 滤波[4][reference], steerable滤波 [5][reference], 全局阈值 [6][reference]、局部阈值[7] [reference]和SLT[2][reference].作者[2][reference]通过测试这些方法得出的结论是，对称局部阈值方法不仅计算复杂度低，还取得了最佳测试结果。对称阈值方法存在的问题是，它不使用任何方向信息，也不提供任何方位信息提供给优化阶段。然而，使用带有特征点位置的方位信息将减少优化阶段的噪声，比如在使用该方位信息[8][reference]来创建车道似然函数时，再如使用Hough变换时（都减少了噪声）。在Hough变换时使用方向信息不仅减少了累加器中的噪音，而且通过仅围绕该特征点的角度的角度范围求解减少了计算复杂性。由于Hough变换的全局特性[9][reference]，较之于其他方法，Hough变换[10-15][reference]是用于车道检测的一种流行的和有效的方法。


#2.车道检测#

##2.1 对称局部阈值##

SLT[2][reference]算法独立地处理图像的每一行，它
基于车道的“暗-明-暗”（Dark-Light-Dark (DLD)）过渡特性来从道路上的阴影和道路的裂痕造成的噪声中辨别出车道线。该算法检查灰度图像上的所有点。第一步，对于每个输入点（IP），算法计算出出现在该点同一行左侧所有点的平均强度值（AverageL），然后再计算输入点右侧的(AverageR)。如果输入点的灰度值减去阈值（Th）比左边和右边的平均值都大，那么这个点就被认为是车道特征点，并在对应的特征图中标记。在最后阶段，通过一个一维的连通分量分析进一步地去除噪声诸如椒盐噪声（salt and pepper noise）。

##2.1 扩展的对称局部阈值##

尽管SLT的计算复杂度低，相对于许多车道特征提取方法，它表现出更好的结果。如前所述，SLT仅使用了车道DLD的过渡特性而忽略了车道线左右边界应当在世界坐标系中是相互平行的特性。在图像坐标系中，由于摄像的角度的映射作用，该属性是无效的。 然而，根据摄像机参数与实际车道宽度，车道线的左右边界之间的取向差应不超过几度。使用该信息，加上车道的DLD过渡特性，可以改善所得到的特征图。
在本文中，为了改善特性图，首先对灰度级图像进行SLT（不包括连通性分析）。对每个初始估计特征点，第二步，分别从左侧和右侧搜索车道边界（在搜索范围内，各边灰度值突变最高的一点）。
如果所得到的车道边界的角度值彼此接近，特征点的方向通过对检测到的车道边界的角度求平均值计算出来。否则，特征点从特征映射中消除。前面所述的特征提取算法如[伪码1](#Algorithm1)所示。图1展示了SLT算法和本文提出的算法的特征图。图1（a）是输入图像，图1（b）是SLT算法不含连接成分分析的特征图，图1（c）是所提出算法不含连接成分分析的特征图。

<a name='Algorithm1'></a>**伪码1** 所提出的特征提取算法
```C
	for Ip ∈ image size do
		if Ip > AverageR + Th and Ip > AverageL + Th then
			Calculate θmax(IareaL) and θmax(IareaR)
			if | θmax(IareaL) − θmax(IareaR) | < θTH then
				θIp = 1/2 ( θmax(IareaL) − θmax(IareaR) )
			end if
		end if
	end for
```
为了量化我们的实验结果以和原始的SLT算法比较，我们使用了由RoMa数据集[2][reference]提供的真实地面车道标记。在一个大的阈值范围内，我们分别使用两种算法针对数据集中的所有图像计算了正确的正值（TP）和所有正值（P）特征点的比，并取平均值。如图 2所示，我们提出的算法基本在全部阈值范围内都优于SLT算法，并使最优平均TP / P比从69％增至86％。【注：曲线中的峰值】

##2.3 距离转换##

SLT算法的最后阶段是连接成分分析，用于在特征映图中消除孤立噪声。为了消除噪声，在文献中提到的工具有很多，例如低通滤波器，中值滤波器或形态学计算。在本文中，我们选用了距离变换的方法。对于每一个特征点，距离变换计算特征点与其最近的非特征点在特征图上的距离。在所得的特征图中，每个点具有权重，不再是布尔值。这种方法具有两个优点：首先，分离的像素具有比未分离的像素点更小的权重值。因此，它们对优化阶段的影响较小；其次，在加权特征图中，出现在车道的中心的特征点具有比其他点（这有助于检测车道的中心）更大的权重值，如图 3所示。图3（a）是输入的彩色图象，图3（b）为所提取的特征图的一部分（左下方的图像），图3（c）为这一部分特征图在距离转换后的输出。

##2.4 Hough变换##

最初，该算法的对最近的几帧图像取平均以从虚线车道线中提取出更长段。提取特征后紧接着进行距离变换，为了估计车道参数，该算法构建了一个2D累加器来进行Hough变换，变换的轴是ρ（Hough变换的原点和车道之间的距离）和θ（夹角角度）。在Hough变换中，累加器的每个单元表示在图像域中的一条线，该线满足以下的等式关系：

ρ  = x.cos(θ) + y.sin(θ) (1)

按照惯例，每个特征点都需要计算对所有可能的θ（-90°到90°之间，由于SLT不提供任何方向信息）一个ρ值。然而，在已知的特征点方向的信息的情况下，该算法可以只对特征点θ值附近的值进行处理（比如θ±1°）。这一过程将使得Hough变换的计算复杂度降低大约60倍，并输出一个更清晰的Hough累加器。对输入图像进行全部取向范围的Hough变换后得到的累加器如图3（d），仅在估计方向附近进行变换后的结果如图3（e）。

##2.5 优化的车道分类##

在本阶段中，车道参数需要使用Hough累加器来估计。对Hough累加器使用简单的阈值化（Simple thresholding）不会是一个足够健壮的解决方案，
因为在实际车道图像中，噪声可能造成检测错误。因此，最好利用道路的结构信息，以减少车道偏离警告错误的情形。左、右车道标记都必须被检测到。因此，将车道分为两个域，在Hough累加器中分为左右域。对于Hough累加器的每个单元，车道分类是通过寻找线和的图像最下面一行的交点来实现，即对于每个单元，交点应通过使用等式2来计算：

Pdown = (ρ − H × sin(θ))/cos(θ) (2)

其中，H是图像的高度、Pdown是图像的车道线和底部行之间的交叉点。Hough累加器中每个单元都要计算Pdown，以区分左、右车道。然而，用来估计交点的方程仅取决于图像分辨率。因此，该算法生成了一个布尔掩模（binary mask）使用图像分辨率（整个视频序列的分辨率相同），并通过简单地乘、将Hough累加值与标记布尔掩码值（binary mask）相乘，算法通过优化的方式对车道分类。
 该算法左、右车道都需要检测。因此，从各个域，一个车道具有最高票被选中。图 3（f）显示了用于霍夫累加器的计算出的掩模。更靠近图像的中心的车道线通常在霍夫累加器具有更高的峰值。然而，如果接近车道没有很好涂漆或被一个障碍物挡住，该车道可能比另一条车道具有更低的可能性值（a lower likelihood）。 在这些情况下，所提出的算法假定车道彼此平行。因此，它使用消失点和道路宽度线索来定义一个新的感兴趣区域（region of interest-ROI）。接着，跳过的车道线通过搜索Hough累加器单元中他们的相应的车道出现在感兴趣区域内的交叉消失点检测到（此句翻译不通）。


#3. 追踪#

在一个帧中检测到左、右车道后，这些车道线被追踪。 最初创建的图像ROI较大，这取决于车道检测的好坏（它们从对HT获得的票数），能够从以后的特征图中进一步去除噪声。
这个ROI由被检测到的车道位置和消失点（vanishing point ）定义，因为任何高于地平线的都是车道检测的噪声。然后，四个参数，包括左、右车道和图象底部行之间的交叉点，图像最底部的行和消失点（Vx，VY）都被跟踪。在随后的帧中，创建的ROI根据本次车道的预测位置而变化。另外，ROI根据所预测的参数的标准偏差收缩或扩张。对于车道改变的情况，当某个预测车道越过中心，预测的车道的位置和ROI都将通过车道宽度线索更新。虽然跟踪方法比较健壮，它偶尔也会失效。两个参数用于及时发现需要放弃跟踪的情形。第一个参数是每个车道从Hough累加器得到的票数在最近30帧的平均值。第二个参数是道路宽度。如果一个车道线分割成两个（此处需要改进翻译）且跟踪算法跟踪的是较远的一条车道，则算法将保持长期得到一个高的票数。然而，跟踪车道不一定是期望的车道。因此为避免这样的情况，算法使用道路宽度来评估何时放弃跟踪重新检测。

#4.  实验结果#

本算法已经过来自市区和农村(具有挑战性)拍摄的视频序列的测试。为了量化所提出的特征提取算法的表现，我们在116种不同的场景拍摄的地面实况图像下进行了测试，最佳的 平均正确正值与平均正值的比例从69％提高到86％。我们也在一个完整的车道探测系统测试了本算法，测试使用了三个具有不同的参数（宽高比，帧速率，分辨率，视场等）的照相机、记录的图像帧数总计达10689帧。测试出的检出率平均水平约96.2％。在这三个视频序列中，仅在序列一中选择了跟踪参数，相同的参数用于序列2和3。 为了尽量减少不同的相机参数的影响，所有的图像调整到相同的分辨率。序列一是用固定在仪表板的相机拍摄的，而序列2和序列3没有将相机固定到车上，是由手持照相机拍摄的。除了上面提到的困难，系列二是在有很多阴影的道路上拍摄的，序列3是在夜间拍摄的。所有的序列都表现高鲁棒性，其中序列一的检出率较其他两个高，这是由故意引入的复杂情况和困难引起的（原文introduced to the other two algorithms有些费解，two sequences？）。详细的检测结果如表1所示，采样视频的结果也可在 http://rwnlabs.co.uk/umar/ 得到。

#5.   结论#

以上我们提出了一个可用于多种情况下的、健壮的环境，车道检测算法。它可以应对维护不良的车道，虚线车道，垂直道路曲率，水平道路曲率，频繁光照变化和夜间场景并提供96.2％的检出率。为了特征图的提取，我们提出了一个扩展的SLT方法。为了对特征提取改进效果进行量化，我们采用了来自RoMa的地面实况车道标线数据集。在几乎所有的阈值（所有可用的阈值）范围内（扩展的STL方法相比传统STL方法）有了明显的改善，最佳阈值点TP/ P比率从69％提高到86％。所估计的特征图，接着再加上距离变换，从而得到一个相对孤立点较低的权重，同时使得车道中心的检测成为可能。而且，从特征图所提供的方位信息降低了Hough变换的计算
复杂性（≈60次）。使用方向信息还可以降低所得的Hough累加器中的噪音。此外，所提出的算法检测使用了车道结构，这是由在Hough累加器中添加车道的分类优化来实现（通过对Hough累加器使用掩模）。


#6. 参考文献#
<a name="reference"></a>

 1. Aharon Bar Hillel, Ronen Lerner, Dan Levi, and Guy Raz, "Recent progress in road and lane detection: a survey, " Machine Vision and Applications, pp. 1-19, 2012.
 1. [Thomas Veit, J-P Tarel, Philippe Nicolle, and Pierre Charbonnier, "Evaluation of road marking feature extraction, " in Intelligent Transportation Systems, 2008. ITSC 2008. 11th International IEEE Conference on. IEEE, 2008, pp. 174-181. ](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=4732564)
 1. [Yue Wang, Eam Khwang Teoh, and Dinggang Shen, "Lane detection and tracking using b-snake, " Image and Vision computing, vol. 22, no. 4, pp. 269-280, 2004. ](http://dx.doi.org/10.1016/j.imavis.2003.10.003)
 1. [Didier Aubert, Karl Kluge, and Chuck Thorpe, "Autonomous navigation of structured city roads, " Proceedings of SPIE Mobile Robot V, 1990. ](http://dx.doi.org/10.1117/12.25463)
 1. [Joel C McCall and Mohan M Trivedi, "An integrated, robust approach to lane marking detection and lane tracking, " in Intelligent Vehicles Symposium, 2004 IEEE. IEEE, 2004, pp. 533-537. ](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=1336440)
 1. [MPN Burrow, HT Evdorides, and MS Snaith, "Segmentation algorithms for road marking digital image analysis, " Proceedings of the ICE-Transport, vol. 156, no. 1, pp. 17-28, 2003. ](http://dx.doi.org/10.1680/tran.2003.156.1.17)
 1. [Alberto Broggi, Andrea Cappalunga, Claudio Caraffi, Stefano Cattani, Stefano Ghidoni, Paolo Grisleri, Pier Paolo Porta, Matteo Posterli, and Paolo Zani, "Terramax vision at the urban challenge 2007, " Intelligent Transportation Systems, IEEE Transactions on, vol. 11, no. 1, pp. 194-205, 2010. ](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=5415547)
 1. Chris Kreucher, Sridhar Lakshmanan, and Karl Kluge, "A driver warning system based on the lois lane detection algorithm, " in Proceedings of IEEE International Conference on Intelligent Vehicles. Stuttgart, Germany, 1998, pp. 17-22.
 1. R Guerreiro and P Aguiar, "Connectivity-enforcing hough transform for the robust extraction of line segments, " 2011. 
 1. Richard O Duda and Peter E Hart, "Use of the hough transformation to detect lines and curves in pictures, " Communications of the ACM, vol. 15, no. 1, pp. 11-15, 1972.
 1. [Joel C McCall and Mohan M Trivedi, "Video-based lane estimation and tracking for driver assistance: survey, system, and evaluation, " Intelligent Transportation Systems, IEEE Transactions on, vol. 7, no. 1, pp. 20-37, 2006. ](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=1603550)
 1. [Amol Borkar, Monson Hayes, and Mark T Smith, "Robust lane detection and tracking with ransac and kalman filter, " in Image Processing (ICIP), 2009 16th IEEE International Conference on. IEEE, 2009, pp. 3261-3264. ](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=5413980)
 1. [Abdulhakam AM Assidiq, Othman O Khalifa, R Islam, and Sheroz Khan, "Real time lane detection for autonomous vehicles, " in Computer and Communication Engineering, 2008. ICCCE 2008. International Conference on. IEEE, 2008, pp. 82-88. ](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=4580573)
 1. [Amol Borkar, Monson Hayes, Mark T Smith, and Sharathchandra Pankanti, "A layered approach to robust lane detection at night, " in Computational Intelligence in Vehicles and Vehicular Systems, 2009. CIVVS'09. IEEE Workshop on. IEEE, 2009, pp. 51-57.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=4938723)
 1. [M Boumediene, A Ouamri, and N Dahnoun, "Lane boundary detection and tracking using nnf and hmm approaches, " in Intelligent Vehicles Symposium, 2007 IEEE. IEEE, 2007, pp. 1107-1111.](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=4290265) 

[link]: http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6855185
[reference]: #reference