# Quick start
- Image:
```shell
./ac_cli -i p1.png
```
- Video:
```shell
./ac_cli video -i p1-1.m4v # default

./ac_cli video -i p1-1.m4v -p opencl --ve hevc_amf --vf nv12 --vb 10000 # custom encoding
```

`--vd, --decoder`, `--vf, --format` and `--ve, --encoder` will pass to `FFmpeg` directly, please refer to the `FFmpeg` document for available values.

- List device info:
```shell
./ac_cli -l
```

- List models:
```shell
./ac_cli --lm
```

- List processors:
```shell
./ac_cli --lp
```

## Arguments
```shell
ac_cli [OPTIONS] [input...] [SUBCOMMANDS]


POSITIONALS:
  input TEXT ...              Input files.

OPTIONS:
  -h,     --help              Print this help message and exit
  -i,     --input TEXT ...    Input files.
  -o,     --output TEXT ...   Output files.
  -m,     --model TEXT [acnet-legacy-gan]
                              Model name, use '--lm' to list
  -p,     --processor TEXT [auto]
                              Processor for upscaling, use `--lp` to list.
  -d,     --device INT [0]    Device index for processor, use `--ld` to list.
  -f,     --factor FLOAT [2]  Factor for upscaling.
  -t,     --threads UINT [0]  Threads for video or multi-input image processing.
          --lm, --models      List models.
          --lp, --processors  List processor info.
  -l,     --ld, --devices     List device info.
  -v,     --lv, --version     Show version info.

SUBCOMMANDS:
  video                       Video processing
```

```shell
ac_cli video [OPTIONS] [input...]


POSITIONALS:
  input TEXT ...              Input files.

OPTIONS:
  -h,     --help              Print this help message and exit
          --vd, --decoder TEXT
                              Decoder to use
          --vf, --format TEXT Decode format
          --ve, --encoder TEXT
                              Encoder to use
          --vb, --bitrate INT Bitrate for encoding, kbit/s
  -i,     --input TEXT ...    Input files.
  -o,     --output TEXT ...   Output files.
  -m,     --model TEXT [acnet-legacy-gan]
                              Model name, use '--lm' to list
  -p,     --processor TEXT [auto]
                              Processor for upscaling, use `--lp` to list.
  -d,     --device INT [0]    Device index for processor, use `--ld` to list.
  -f,     --factor FLOAT [2]  Factor for upscaling.
  -t,     --threads UINT [0]  Threads for video or multi-input image processing.
          --lm, --models      List models.
          --lp, --processors  List processor info.
  -l,     --ld, --devices     List device info.
  -v,     --lv, --version     Show version info.
```
