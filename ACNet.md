# What is ACNet
***ACNet*** is the abbreviation of ***Anime4KCPP Net***, designed for high-performance anime style image and video upscaling, so it has nothing to do with ***[Asymmetric Convolution Net](https://github.com/DingXiaoH/ACNet)***, although they have the same abbreviation.  ACNet is Anime4KCPP own CNN based algorithm.

# Structure
ACNet use less convolutions per layer (Up to 8) but more layers to get less parameters while ensuring quality.  
Waifu2x's Upconv_7 has 552,480 parameters total, and 7 layers.  
ACNet has 4,784‬ parameters total, and 10 layers.

# Performance
In VapourSynth plugin of Anime4KCPP with ACNet on  

i7 8750h + GTX1060 + 32G ram  
Upscale 480P(720x480) to 960P(1440x960)  
input: YUV444  
FPS: 93  
input:RGB24  
FPS: 86  

i5 4590 + GTX1050 + 8G ram  
Upscale 480P(720x480) to 960P(1440x960)  
input: YUV444  
FPS: 76  
input:RGB24  
FPS: 60  