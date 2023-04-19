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

## Model Structure

Based on VITS, the decoder was changed to NSF-HiFiGAN, the input was changed to ContentVec, ContentVec prediction by pitch decoder and clustering during inference was added to reduce input speech leakage, and Conv1d was added before the original network.

## Alternatives

This repository may be becoming more outdated day by day. It is a good idea to try your hand at other projects.

- [liujing04/Retrieval\-based\-Voice\-Conversion\-WebUI](https://github.com/liujing04/Retrieval-based-Voice-Conversion-WebUI), [ddPn08/rvc\-webui](https://github.com/ddPn08/rvc-webui) Hyperparameters and model size are almost the **same**, but additional features have been implemented in inference to reduce speaker information leakage. ~It is rumored by some people that training is quite faster than so-vits-svc, but it is doubtful. Conversely, if you feel that the quality is inferior, maybe you are simply lacking in training.~
- [PlayVoice/so\-vits\-svc\-5\.0](https://github.com/PlayVoice/so-vits-svc-5.0) Again, all parts (decoder, feature extractor etc.) were changed.
- [PlayVoice/lora\-svc](https://github.com/PlayVoice/lora-svc) Similar to the repository above, but using LoRA.
- [yxlllc/DDSP\-SVC](https://github.com/yxlllc/DDSP-SVC) High speed audio conversion with [DDSP](https://github.com/magenta/ddsp) vocoder.
- [fishaudio/fish\-diffusion](https://github.com/fishaudio/fish-diffusion) [HiFiSinger](https://github.com/CODEJIN/HiFiSinger) and [DiffSinger](https://github.com/MoonInTheRiver/DiffSinger) are elaborately implemented.

~We have tried to implement some of these, but it was too difficult. ([#340](https://github.com/voicepaw/so-vits-svc-fork/pull/340))~

If you are thinking of creating a speech synthesis repository, please take a look at this repository and fish-diffusion's [Pytorch Lightning](https://github.com/Lightning-AI/lightning) implementation to write beautiful code that would increase code reusability and make everyone happy. Also, if you like this template, you can see [34j/pypackage\-template\-fork](https://github.com/34j/pypackage-template-fork).

## Hyperparameter Tuning

Most parameters have not been changed from those in [VITS](https://github.com/jaywalnut310/vits) and seems to be "empirical" ~(or left alone)~.

Changing the `train` parameter basically will not cause the need to reset the model; changing LR, etc. may improve the training speed. The `segment_size` parameter is the length of the audio and the tensor to be passed to the decoder, and increasing it may increase the training speed of the decoder, but may not make much difference because of increased VRAM usage.

Changing the `model` parameter may reset some or all of the weights. The current model may be too large for one speaker or may not. Simply reducing the number of channels does not seem to be effective. Changing the decoder to `MS-iSTFT-Generator` etc. seems to double the inference speed.

The `ssl_dim` is the number of input channels, and the correct number of output channels for the officially trained `ContentVec` model is 768, but after applying final_proj it is 256.

Lacking understanding about this model and need to study more basics .... I shouldn't waste my time at the computer working on these too unimportant bugs...

### Samples

Note that these trained models differ in some training hyperparameters, so this is not an exact comparison.
Training was conducted using the same initial weights. Weights that did not match the size were reset. The dataset contains 150 audio files.

[NSF](https://nii-yamagishilab.github.io/samples-nsf/)-[Hifi-GAN](https://github.com/jik876/hifi-gan) Generator, ~1.3?k epochs, 192/768 channels

https://user-images.githubusercontent.com/55338215/233058257-70504ccb-7fed-4850-890c-8da63c2bc965.mp4

[MS-iSTFT](https://github.com/MasayaKawamura/MB-iSTFT-VITS) Generator, 29.4k epochs, 192/768 channels (somehow has noise)

https://user-images.githubusercontent.com/55338215/233056462-2b168ae9-5958-4239-9c56-7e202b5b18b2.mp4

NSF-Hifi-GAN Generator, 17.4k epochs, 32/64 channels

https://user-images.githubusercontent.com/55338215/233056969-f93e557f-8ecf-49e6-9846-78a31d4738c2.mp4



## GPU Specs

<table cellspacing="0" style="border-collapse: collapse;">
  <tbody>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">Name</td>
      <td class="" style="width: 54px; height: 18.75px;">fp32 (TFLOPS)</td>
      <td class="" style="width: 54px; height: 18.75px;">fp16 (TFLOPS)</td>
      <td class="" style="width: 54px; height: 18.75px;">VRAM (GB)</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">T4</td>
      <td class="" style="width: 54px; height: 18.75px;">8.141</td>
      <td class="" style="width: 54px; height: 18.75px;">65.13</td>
      <td class="" style="width: 54px; height: 18.75px;">16</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">P100</td>
      <td class="" style="width: 54px; height: 18.75px;">9.626</td>
      <td class="" style="width: 54px; height: 18.75px;">19.05</td>
      <td class="" style="width: 54px; height: 18.75px;">16</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">P4000</td>
      <td class="" style="width: 54px; height: 18.75px;">5.304</td>
      <td class="" style="width: 54px; height: 18.75px;">0.08288</td>
      <td class="" style="width: 54px; height: 18.75px;">8</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">P5000</td>
      <td class="" style="width: 54px; height: 18.75px;">8.873</td>
      <td class="" style="width: 54px; height: 18.75px;">0.1386</td>
      <td class="" style="width: 54px; height: 18.75px;">16</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">P6000</td>
      <td class="" style="width: 54px; height: 18.75px;">12.63</td>
      <td class="" style="width: 54px; height: 18.75px;">0.1974</td>
      <td class="" style="width: 54px; height: 18.75px;">24</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">V100 PCIe</td>
      <td class="" style="width: 54px; height: 18.75px;">14.13</td>
      <td class="" style="width: 54px; height: 18.75px;">28.26</td>
      <td class="" style="width: 54px; height: 18.75px;">16/32</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">V100 SXM2</td>
      <td class="" style="width: 54px; height: 18.75px;">15.67</td>
      <td class="" style="width: 54px; height: 18.75px;">31.33</td>
      <td class="" style="width: 54px; height: 18.75px;">16/32</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">RTX4000</td>
      <td class="" style="width: 54px; height: 18.75px;">7.119</td>
      <td class="" style="width: 54px; height: 18.75px;">14.24</td>
      <td class="" style="width: 54px; height: 18.75px;">8</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">RTX5000</td>
      <td class="" style="width: 54px; height: 18.75px;">11.15</td>
      <td class="" style="width: 54px; height: 18.75px;">22.3</td>
      <td class="" style="width: 54px; height: 18.75px;">16</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">A4000</td>
      <td class="" style="width: 54px; height: 18.75px;">19.17</td>
      <td class="" style="width: 54px; height: 18.75px;">19.17</td>
      <td class="" style="width: 54px; height: 18.75px;">16</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">A5000</td>
      <td class="" style="width: 54px; height: 18.75px;">27.77</td>
      <td class="" style="width: 54px; height: 18.75px;">27.77</td>
      <td class="" style="width: 54px; height: 18.75px;">24</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">A6000</td>
      <td class="" style="width: 54px; height: 18.75px;">38.71</td>
      <td class="" style="width: 54px; height: 18.75px;">38.71</td>
      <td class="" style="width: 54px; height: 18.75px;">48</td>
    </tr>
    <tr>
      <td class="" style="width: 54px; height: 18.75px;">A100 PCIe/SXM4</td>
      <td class="" style="width: 54px; height: 18.75px;">19.49</td>
      <td class="" style="width: 54px; height: 18.75px;">77.97</td>
      <td class="" style="width: 54px; height: 18.75px;">40/80</td>
    </tr>
  </tbody>
</table>

<img src="https://user-images.githubusercontent.com/55338215/228223591-d4f732d5-8b45-4d1a-b348-632f484cb6d9.png" style="filter: invert(100%);"/>
Citing [The Best GPUs for Deep Learning in 2023 — An In\-depth Analysis](https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/#) https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/#, viewed 2023/03/28

## View GPU Usage from console

[wookayin/gpustat: 📊 A simple command\-line utility for querying and monitoring GPU status](https://github.com/wookayin/gpustat).

## Debugging realtime inference on YouTube, etc. with [RTX Voice](https://www.nvidia.com/en-us/geforce/guides/nvidia-rtx-voice-setup-guide/)

- Windows: `Speakers (NVidia RTX Voice)`
- RTX Voice Input: `(Default Device)`
- RTX Voice Output: `CABLE Input (VB-Audio Virtual Cable)
- so-vits-svc-fork GUI Input: `CABLE Output (VB-Audio Virtual Cable)
- so-vits-svc-fork GUI Output: `(your device)`
