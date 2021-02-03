# Hardware Requirements
- Windows x64 (For 32bit, you need build it by yourself).
- A GPU which is support OpenCL1.2 or higher. recommend:
    - 4 cores CPU or higher
    - Intel HD4600 or higher for 480P to 960P playback
    - Nvidia GTX1050 or higher for 720P to 2K playback
    - A video card with GDDR6 video memory (eg. Nvidia GTX1660Super) is recommended for 1080P to 4K playback (There are certain requirements for the bandwidth of video memory)

# Supported Player
Any player which is support to mount external DirectShow filters, such as MPC-HC, MPC-BE and potplayer.

# Input Color Format
- YV12
- NV12
- IYUV(I420)
- RGB24
- RGB32
- P010
- P016

# Other Information
Beacuse DirectShow framework is old and has few documents, any bug reports may not be resolved in time, before report it, try to change the input color format. NV12, P010 and P016 is recommended for best performance and compatibility.
