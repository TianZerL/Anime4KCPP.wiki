# Quick start
- Image:

        Anime4KCPP -i "source image path" -o "destination image path"

- Video:

        Anime4KCPP -i "source video path" -o "destination video path" -v

# Arguments

Use `-?` for detail, or see [here](https://github.com/TianZerL/Anime4KCPP#arguments)

# Shorthand
eg: `-vqh 1` equal to `-v -q -h 1`

# GPU acceleration
Use `-l` to list the available platform IDs and device IDs:

    Anime4KCPP -l

The result may like this:  

![List GPU](./image/List_GPU.png)

Use `-q` to enable GPU acceleration and `-h` to specify the platform, `-d` to specify the device:  

    Anime4KCPP -i "source video path" -o "destination video path" -v -q -h 1 -d 0

***If you don't specify them or input an ID which is not correct, it will be treated as 0***

# Filters
***Filters is not GPU accelerated, and normally not needed for video processing***

Enable filters can make the result be better, now Anime4kCPP support following filters:

  - Median blur [0000001]
  - Mean blur [0000010]
  - [CAS Sharpening](https://gpuopen.com/gaming-product/fidelityfx) [0000100]
  - Gaussian blur weak [0001000]
  - Gaussian blur [0010000]
  - Bilateral filter [0100000]
  - Bilateral filter faster [1000000]

You can freely combine them by their binary.  
eg: Gaussian blur weak + Bilateral filter = 0001000 | 0100000 = 0101000(B)= 40(D)  

you can use ```-b``` to enable preprocessing filters function, and then use ```-r``` to custom your own combination, normally, if you don't specify the ```-r``` manually it will be 4. You can use command like this:

    Anime4KCPP -i input.png -o output.png -b -r 44


Easily use ```-a``` to enable postprocessing filters function, and then use ```-e``` to custom your own combination, normally, if you don't specify the ```-e``` manually it will be 40. You can use command like this to enable Gaussian blur and Bilateral filter:

    Anime4KCPP -i input.png -o output.png -a -e 48

I recommend use 40(Gaussian blur weak + Bilateral filter) for image that < 1080P, 48(Gaussian blur + Bilateral filter) for image that >= 1080P, and 72(Gaussian blur weak + Bilateral filter faster) for video that < 1080P, 80(Gaussian blur + Bilateral filter faster) for video that >=1080P.

It is not sure which will be better between pre and post processing, it depends on the specific image, you can try different combination for best quality.

CAS is an adaptive sharpening technology which is open source by AMD, simple but efficient.

# Directory processing

Anime4KCPP CLI will automatically assess if the input is a directory, if the it is, Anime4KCPP will treated the output as a directory.  
You need make sure all the files are image or all the files are video, otherwise it will be fail.

# About fast mode

Fast mode is only for CPU, if you enabled GPU acceleration, it will be ignore.  
Fast mode will be more aliasing, but may be faster (usually less than 5s, so you don't need to enable it normally).
