
Mobileye技术调研
================

关键字：安全辅助驾驶(Safety Driving Assist，简称SDA)

以产品 C2-270 为例，Moblileye 主要由 3 个部分组成：摄像头组件（包含摄像头，扬声器，主控芯片），EyeWatch（显示器）和 OBD 接线盒。

![Mobileye产品图片](../images/mobileye/c2-270.jpg)

Mobileye的技术主要集中在芯片上，采用由Mobileye和ST（意法半导体，全球最大的半导体公司之一）共同研发的EyeQ 视觉处理芯片。2015年，Mobileye发布第四代ADAS视觉处理器EyeQ4，相关产品将从2018年开始应用在新下线车型中。

值得一提的是由TRW生产的、采用EyeQ处理器的S-CAM系列摄像头。**TRW**，天合汽车集团(TRW Automotive Holdings Corp.)是全球领先的汽车安全系统供应商，汽车安全系统的先驱和领导者，世界十大汽车零部件供应商之一。S-Cam2系列已经为TRW赢得了丰硕的业务份额，而S-CAM 3（采用EyeQ 3）的处理能力是2代的6倍。S-CAM 3在2013年法兰克福车展上首次展出，它还提供了更广阔的垂直水平视野（从上一代的水平42°、垂直27°提升至水平52°、垂直39°）和成像清晰度（752x480提升到1280x960）。2014年10月，TRW发布最新一代车载摄像系统 S-Cam4 系列，新一代单镜头摄像头预计在2018年投产。

![s-cam4图片](./images/mobileye/s-cam4.jpg)
s-cam4

Mobileye的产品采用的摄像头是Micron MT9V022/MT9V023，淘宝价仅150元左右，可见成本之低。计划在算法完成后进行摄像头和嵌入式平台的选购，之前做过相关实践，系统搭建比较繁琐，至少需要二周时间。

参考资料
========

 * [Mobileye，一个造了 10 年的「摄像头」？](http://geekcar.net/archives/7849)
 * [ST研发第三代视觉驾驶辅助系统级芯片](http://www.eepw.com.cn/article/125592.htm)
 * [Mobileye发布第四代ADAS视觉处理器](http://www.eeworld.com.cn/qcdz/2015/0316/article_10527.html)
 * [TRW发布最新一代车载摄像系统](http://www.cnautonews.com/qclbj/l_yp/201410/t20141008_328146.htm)
 * [天合最新视觉摄像头S-CAM 3功能解读](http://auto.enorth.com.cn/system/2013/09/18/011320391.shtml)
 * [汽车智能化：谈“远景”时切莫忽视了“根基”——访TRW中国区销售及业务拓展副总裁 郭惠俊](http://auto.gasgoo.com/News/2014/12/1605254425446032003889ALL.shtml)
