# Audio Codec Comparison Guide

This document provides a comprehensive comparison between AudioDec and other neural audio codecs, as well as an overview of classic audio codecs.

## Table of Contents
- [Neural Audio Codecs](#neural-audio-codecs)
  - [AudioDec](#audiodec)
  - [Google SoundStream](#google-soundstream)
  - [Google Lyra](#google-lyra)
  - [Comparison Summary](#comparison-summary)
- [Classic Audio Codecs](#classic-audio-codecs)
  - [Opus](#opus)
  - [AAC](#aac-advanced-audio-coding)
  - [MP3](#mp3-mpeg-1-audio-layer-3)
  - [Speex](#speex)
  - [AMR](#amr-adaptive-multi-rate)
  - [G.711 and G.722](#g711-and-g722)
  - [FLAC](#flac-free-lossless-audio-codec)

---

## Neural Audio Codecs

### AudioDec

AudioDec is an open-source streaming high-fidelity neural audio codec developed by Meta Research. 

**Key Features:**
- **Sample Rate**: 48 kHz (also supports 24 kHz)
- **Bitrate**: 12.8 kbps (lowest), 24 kbps, 6.4 kbps (24 kHz)
- **Latency**: ~6 ms (GPU), ~10 ms (CPU)
- **Architecture**: Two-stage training paradigm
  - Stage 1: Symmetric AutoEncoder (symAD)
  - Stage 2: AutoEncoder + Vocoder (AD v0/v1/v2)
- **Open Source**: Fully open-source with pre-trained models
- **Quantization**: Residual Vector Quantization (RVQ)
- **Training**: Efficient two-stage training paradigm

**Technical Highlights:**
1. Modularized architecture separating encoder, quantizer, and decoder/vocoder
2. Efficient training paradigm that allows training a new encoder in just a few hours
3. Support for real-time streaming applications
4. Built-in denoising capability by updating only the encoder

### Google SoundStream

SoundStream is a neural audio codec developed by Google Research, published in 2021.

**Key Features:**
- **Sample Rate**: 24 kHz
- **Bitrate**: 3-18 kbps (scalable)
- **Architecture**: End-to-end encoder-decoder with RVQ
- **Quantization**: Residual Vector Quantization (RVQ) with 3-18 codebooks
- **Training**: Joint training with adversarial and reconstruction losses

**Technical Highlights:**
1. Single end-to-end model for encoding and decoding
2. Scalable bitrate through adjustable number of quantizers
3. Designed for general audio (speech and music)
4. Uses SEANet-based encoder/decoder architecture

### Google Lyra

Lyra is a low-bitrate speech codec developed by Google, optimized for low-bandwidth communication.

**Key Features:**
- **Sample Rate**: 16 kHz (v1), 32 kHz (v2)
- **Bitrate**: 3.2 kbps (v1), 3.2-9.2 kbps (v2)
- **Target Use**: Ultra-low bandwidth speech communication
- **Architecture**: 
  - v1: Generative model (WaveGRU-based vocoder)
  - v2: Based on SoundStream architecture
- **Deployment**: Optimized for mobile and embedded devices

**Technical Highlights:**
1. Extremely low bitrate optimized for speech
2. Designed specifically for mobile deployment
3. Uses learned features (like mel-spectrogram features) for compression
4. Strong focus on real-world deployment scenarios

### Comparison Summary

| Feature | AudioDec | SoundStream | Lyra |
|---------|----------|-------------|------|
| **Sample Rate** | 48 kHz / 24 kHz | 24 kHz | 16-32 kHz |
| **Bitrate** | 6.4-24 kbps | 3-18 kbps | 3.2-9.2 kbps |
| **Latency (GPU)** | ~6 ms | ~20-40 ms | ~20-50 ms |
| **Latency (CPU)** | ~10 ms | Higher | ~10-20 ms |
| **Open Source** | ✓ Full | ✗ Partial | ✗ Limited |
| **Pre-trained Models** | ✓ Available | ✗ Not public | ✗ Limited |
| **Target Application** | High-fidelity speech | General audio | Low-bandwidth speech |
| **Quantization** | RVQ | RVQ | RVQ/Learned |
| **Training Paradigm** | Two-stage | End-to-end | End-to-end |
| **Modular Design** | ✓ | ✗ | ✗ |
| **Denoising Support** | ✓ Built-in | ✗ | ✗ |

**Key Differences:**

1. **Open Source Accessibility**: AudioDec is fully open-source with pre-trained models, making it more accessible for research and development compared to SoundStream and Lyra.

2. **Training Paradigm**: AudioDec uses a two-stage training approach that separates the encoder-quantizer training from the decoder/vocoder training, enabling more efficient model updates and customization.

3. **Latency**: AudioDec achieves lower latency (~6 ms GPU, ~10 ms CPU), making it more suitable for real-time communication applications.

4. **Sample Rate**: AudioDec supports higher sample rates (48 kHz), providing higher audio fidelity for applications that require it.

5. **Modular Architecture**: AudioDec's modular design allows for flexible updates (e.g., updating only the encoder for denoising) without retraining the entire model.

6. **Bitrate Focus**: Lyra focuses on ultra-low bitrate (3.2 kbps) for bandwidth-constrained scenarios, while AudioDec and SoundStream offer more flexibility in bitrate selection.

---

## Classic Audio Codecs

### Opus

**Overview**: Opus is a versatile, open-source audio codec developed by Xiph.Org Foundation and standardized by IETF.

**Key Features:**
- **Bitrate**: 6-510 kbps
- **Sample Rate**: 8-48 kHz
- **Latency**: 2.5-60 ms (configurable)
- **Use Cases**: VoIP, video conferencing, streaming, storage

**Technical Details:**
- Combines SILK (speech) and CELT (music) technologies
- Excellent for both speech and music
- Widely adopted in WebRTC, Discord, WhatsApp

**Comparison with AudioDec**: Opus is a traditional signal processing codec with lower computational requirements but may not achieve the same audio quality at very low bitrates that neural codecs can provide.

### AAC (Advanced Audio Coding)

**Overview**: AAC is a lossy audio compression format standardized by ISO/IEC.

**Key Features:**
- **Bitrate**: 8-529 kbps (typical: 96-320 kbps)
- **Sample Rate**: Up to 96 kHz
- **Profiles**: AAC-LC, HE-AAC, HE-AAC v2
- **Use Cases**: Streaming (YouTube, Apple Music), broadcasting, storage

**Technical Details:**
- Superior to MP3 at similar bitrates
- Widely supported across platforms
- Used in MPEG-4 containers

### MP3 (MPEG-1 Audio Layer 3)

**Overview**: MP3 is one of the most widely recognized audio formats, standardized in 1993.

**Key Features:**
- **Bitrate**: 32-320 kbps (typical: 128-320 kbps)
- **Sample Rate**: 16-48 kHz
- **Use Cases**: Music storage, podcasts, legacy applications

**Technical Details:**
- Uses psychoacoustic modeling
- Excellent compatibility across all devices
- Generally considered lower quality than AAC at the same bitrate

### Speex

**Overview**: Speex is an open-source audio codec specifically designed for speech.

**Key Features:**
- **Bitrate**: 2.15-44.2 kbps
- **Sample Rate**: 8, 16, 32 kHz
- **Latency**: ~30 ms
- **Use Cases**: VoIP, voice recording

**Technical Details:**
- Uses CELP (Code-Excited Linear Prediction)
- Integrated noise suppression and echo cancellation
- Now largely superseded by Opus

### AMR (Adaptive Multi-Rate)

**Overview**: AMR is a speech codec developed for mobile telephony.

**Key Features:**
- **Variants**: AMR-NB (narrow-band), AMR-WB (wide-band)
- **Bitrate**: 4.75-23.85 kbps
- **Sample Rate**: 8 kHz (NB), 16 kHz (WB)
- **Use Cases**: 3G/4G mobile networks, voice calls

**Technical Details:**
- Standard for GSM and 3GPP networks
- Adaptive bitrate based on network conditions
- Optimized for speech transmission

### G.711 and G.722

**Overview**: ITU-T standards for telephony audio codecs.

**G.711 Features:**
- **Bitrate**: 64 kbps
- **Sample Rate**: 8 kHz
- **Encoding**: PCM (μ-law or A-law)
- **Use Cases**: PSTN, traditional VoIP

**G.722 Features:**
- **Bitrate**: 48-64 kbps
- **Sample Rate**: 16 kHz
- **Encoding**: Sub-band ADPCM
- **Use Cases**: HD voice, professional telephony

### FLAC (Free Lossless Audio Codec)

**Overview**: FLAC is an open-source lossless audio codec.

**Key Features:**
- **Compression**: ~50-60% of original size
- **Sample Rate**: Up to 655,350 Hz
- **Bit Depth**: Up to 32 bits
- **Use Cases**: Archival, audiophile applications, master recordings

**Technical Details:**
- Lossless compression (perfect reconstruction)
- Fast decoding
- Streaming-friendly

---

## Summary Table: Classic vs Neural Codecs

| Codec Type | Representative | Bitrate Range | Typical Latency | Complexity |
|------------|----------------|---------------|-----------------|------------|
| **Neural** | AudioDec | 6.4-24 kbps | 6-10 ms | High (GPU/CPU) |
| **Neural** | SoundStream | 3-18 kbps | 20-40 ms | High (GPU/CPU) |
| **Neural** | Lyra | 3.2-9.2 kbps | 10-50 ms | Medium-High |
| **Traditional** | Opus | 6-510 kbps | 2.5-60 ms | Low |
| **Traditional** | AAC | 8-529 kbps | 20-30 ms | Low |
| **Traditional** | MP3 | 32-320 kbps | ~20 ms | Low |
| **Speech** | AMR-WB | 6.6-23.85 kbps | ~25 ms | Low |
| **Lossless** | FLAC | ~500-1000 kbps | Variable | Low |

---

## When to Use Each Codec

| Use Case | Recommended Codec | Reason |
|----------|------------------|--------|
| High-quality real-time speech | **AudioDec** | Low latency, high quality at low bitrate |
| Ultra-low bandwidth speech | **Lyra** | Designed for 3.2 kbps scenarios |
| General audio streaming | **Opus** | Versatile, widely supported |
| Music storage | **FLAC/AAC** | Lossless for archival, AAC for streaming |
| Legacy compatibility | **MP3** | Universal support |
| Mobile telephony | **AMR-WB** | Standard for cellular networks |
| Research & Development | **AudioDec** | Open-source, modular, customizable |

---

## References

- AudioDec: [Paper](https://ieeexplore.ieee.org/document/10096509) | [Demo](https://bigpon.github.io/AudioDec_demo/)
- SoundStream: [Paper](https://arxiv.org/abs/2107.03312)
- Lyra: [Blog](https://opensource.googleblog.com/2021/02/lyra-new-very-low-bitrate-codec-for.html)
- Opus: [Website](https://opus-codec.org/)
- Xiph.org: [Codec Comparisons](https://wiki.xiph.org/Codec_Comparisons)
