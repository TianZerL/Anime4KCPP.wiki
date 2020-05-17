# Quick start

        import vapoursynth as vs
        import mvsfunc as mvf
        core = vs.get_core()

        src = core.lsmas.LWLibavSource(source=r"Your video path", threads = 8)

        #Anime4KCPP only supports RGB24 input||Anime4KCPP仅支持RGB24输入
        src = mvf.ToRGB(src, depth = 8)

        src = core.anime4kcpp.Anime4KCPP(src = src, GPUMode = 1, zoomFactor = 2)

        #444 is faster than 420 if it is converted from RGB24.
        src = mvf.ToYUV(src,css="444")

        src.set_output()

# Install
Download the Anime4K_VapourSynth_plugin package or build it from source, copy all the dll files to your vapoursynth64/plugins, that's it!

# Functions

        core.anime4kcpp.listGPUs()

This function will list the available platform IDs and device IDs, you can use them to specify the GPU for processing.

        core.anime4kcpp.Anime4KCPP(src, passes, pushColorCount, strengthColor, strengthGradient, zoomFactor, GPUMode, platformID, deviceID)

This is the main function of Anime4KCPP, please notice that ***only RGB24 input is supported***.
## parameters: description (type [=default])
- passes: Passes for processing (int [=2])
- pushColorCount: Limit the number of color pushes, make sure the edge won't be too thin (int [=2])
- strengthColor:  Strength for pushing color,range 0 to 1,higher for thinner (double [=0.3])
- strengthGradient: Strength for pushing gradient,range 0 to 1,higher for sharper (double [=1])
- zoomFactor: upscaling ratio for resizing (double [=1])
- GPUMode: Enable GPU acceleration (int [=0])
- platformID, deviceID: For specifying the GPU (int [=0])