<!-- SECOURSES:START -->
<div align="center">

# SpeechSplit: Voice and Speaking Style Conversion in PyTorch

**SpeechSplit is a research project that separates speech into content, timbre, rhythm and pitch, so that each part of a speaking style can be converted on its own.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=ZRrzvD4wNys"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [auspicious3000/SpeechSplit](https://github.com/auspicious3000/SpeechSplit)

This is the PyTorch code of the 2020 paper Unsupervised Speech Decomposition via Triple Information Bottleneck. The code includes a demo notebook, the training scripts and a very small sample dataset. The research and the code are the work of the paper's authors.

SECourses added this copy in January 2021. For voice conversion with a finished app, see the RVC tutorial and post below.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ZRrzvD4wNys"><img src="https://img.youtube.com/vi/ZRrzvD4wNys/maxresdefault.jpg" width="100%" alt="Is RVC Still the Best AI Voice Changer? Full Speech and Song Conversion Test"></a><br><a href="https://www.youtube.com/watch?v=ZRrzvD4wNys"><b>Is RVC Still the Best AI Voice Changer? Full Speech and Song Conversion Test</b></a><br><a href="https://furkangozukara.com/videos/the-ultimate-guide-to-ai-voice-cloning-rvc-webui-zero-to-hero/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Best Local TTS Voice Cloning in 2026 With IndexTTS 2.5, OmniVoice and AuK](https://furkangozukara.com/guides/best-local-tts-voice-cloning/): Best local TTS voice cloning 2026 options compared, with IndexTTS 2.5, OmniVoice and AuK for cloning and training, RVC for conversion, and GPUs from 6 GB.
- [Voice, Text-to-Speech, Transcription and Music AI](https://furkangozukara.com/topics/voice-tts-music/): Ultimate TTS and voice cloning, IndexTTS, RVC, Whisper-WebUI transcription, ACE-Step and LeVo song generators, MMAudio and other audio apps.

## 🧩 Related SECourses apps and posts

- **[RVC WebUI Premium: 1-Click Voice Conversion and Training App](https://www.patreon.com/posts/149104996)**: RVC WebUI Premium converts and trains voices, with real-time microphone voice changing, voice merging and batch folder processing, using under 4 GB VRAM. ([guide](https://furkangozukara.com/apps/rvc-webui-premium-1-click-voice-conversion-and-training-app/))
- **[RVC WebUI: The Ultimate AI Voice Cloning Guide (Zero to Hero)](https://www.patreon.com/posts/156317821)**: RVC WebUI tutorial for the SECourses Premium voice changer: convert speech or song vocals, change your voice live and train custom voices with under 4 GB VRAM. ([guide](https://furkangozukara.com/apps/rvc-webui-the-ultimate-ai-voice-cloning-guide-zero-to-hero/))
- **[Ultimate TTS: Voice Cloning & Training App With IndexTTS 2.5 & OmniVoice](https://www.patreon.com/posts/139297407)**: Ultimate Text to Speech Generator clones any voice from a short clip and trains your own voice; IndexTTS 2.5 made 31 s of speech in 18 s on an RTX 5090. ([guide](https://furkangozukara.com/apps/ultimate-tts-voice-cloning-training-app-with-indextts-2-5-omnivoice/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

<!-- SECOURSES:END -->

# Unsupervised Speech Decomposition Via Triple Information Bottleneck

This repository provides a PyTorch implementation of [SpeechSplit](https://arxiv.org/abs/2004.11284), which enables more detailed speaking style conversion by disentangling speech into content, timbre, rhythm and pitch.

This is a short video that explains the main concepts of our work. If you find this work useful and use it in your research, please consider citing our paper.

[![SpeechSplit](./assets/cover.png)](https://youtu.be/sIlQ3GcslD8)

```
@article{qian2020unsupervised,
  title={Unsupervised speech decomposition via triple information bottleneck},
  author={Qian, Kaizhi and Zhang, Yang and Chang, Shiyu and Cox, David and Hasegawa-Johnson, Mark},
  journal={arXiv preprint arXiv:2004.11284},
  year={2020}
}
```


## Audio Demo

The audio demo for SpeechSplit can be found [here](https://auspicious3000.github.io/SpeechSplit-Demo/)

## Dependencies
- Python 3.6
- Numpy
- Scipy
- PyTorch >= v1.2.0
- librosa
- pysptk
- soundfile
- matplotlib
- wavenet_vocoder ```pip install wavenet_vocoder==0.1.1```
  for more information, please refer to https://github.com/r9y9/wavenet_vocoder


## To Run Demo

Download [pre-trained models](https://drive.google.com/file/d/1JF1WNS57wWcbmn1EztJxh09xU739j4_g/view?usp=sharing) to ```assets```

Download the same WaveNet vocoder model as in [AutoVC](https://github.com/auspicious3000/autovc) to ```assets```

Run ```demo.ipynb``` 

Please refer to [AutoVC](https://github.com/auspicious3000/autovc) if you have any problems with the vocoder part, because they share the same vocoder scripts.


## To Train

Download [training data](https://drive.google.com/file/d/1r1WK8c2QpjYaxKGGCap8Rm7uopBGJGNy/view?usp=sharing) to ```assets```.
The provided training data is very small for code verification purpose only.
Please use the scripts to prepare your own data for training.

1. Extract spectrogram and f0: ```python make_spect_f0.py```

2. Generate training metadata: ```python make_metadata.py ```

3. Run the training scripts: ```python main.py```

Please refer to Appendix B.4 for training guidance.


## Final Words

This project is part of an ongoing research. We hope this repo is useful for your research. If you need any help or have any suggestions on improving the framework, please raise an issue and we will do our best to get back to you as soon as possible.


