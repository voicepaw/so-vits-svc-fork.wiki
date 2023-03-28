Welcome to the so-vits-svc-fork wiki!

## Creating a virtual environment

Windows:

```shell
py -3.10 -m venv venv
venv\Scripts\activate
```

Linux/MacOS:

```shell
python3.10 -m venv venv
source venv/bin/activate
```

Anaconda:

```shell
conda create -n so-vits-svc-fork python=3.10 pip
conda activate so-vits-svc-fork
```

Installing without creating a virtual environment may cause a `PermissionError` if Python is installed in Program Files, etc.

## FP16 Inference

FP16 inference may be possible by adding "half" to the model name. This may be useful when using RTX4000 or later.
<details>
    <summary>Relative Performance</summary> 
<img src="https://user-images.githubusercontent.com/55338215/228223591-d4f732d5-8b45-4d1a-b348-632f484cb6d9.png" style="filter: invert(100%)  !important;"/>
Citing [The Best GPUs for Deep Learning in 2023 — An In\-depth Analysis](https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/#) https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/#, viewed 2023/03/28
</details>

## Debugging realtime inference on YouTube, etc. with RTX Voice

- Windows: `Speakers (NVidia RTX Voice)`
- RTX Voice Input: `(Default Device)`
- RTX Voice Output: `CABLE Input (VB-Audio Virtual Cable)
- so-vits-svc-fork GUI Input: `CABLE Output (VB-Audio Virtual Cable)
- so-vits-svc-fork GUI Output: `(your device)`
