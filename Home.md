## Welcome to the opencv_ros_work wiki!

1. 本工程主要用于双目摄像头的研究和验证使用.
2. 工程中的代码需要安装工具cmake和g++,并且使用cmake和make编译之后才可以使用.
3. 初始化工程中,ros_opencv/v4l2路径中针对与在一个hub总线上的两个摄像头无法同时打开的问题做了处理：
>* (1) 使用v4l2打开摄像头,并且配置摄像头的格式为MJPEG
>* (2) 使用OpenCV进行图像的采集(q键为采集图像) 
