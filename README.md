# Encrypting Image in Audio Using Steganography
Signal Processing & Application Laborotory Project
## Project Overview

Steganography is a widely used technique for concealing secret data within a carrier medium during transmission to ensure information security. Unlike conventional audio steganography methods, this project introduces an approach to securely embed an image within an audio signal. 

The proposed method is evaluated both qualitatively and quantitatively against established techniques—including Least Significant Bit (LSB) coding, Spread Spectrum coding, and Phase coding. Results demonstrate that this approach overcomes several limitations of traditional methods while achieving reliable image recovery.

---

## System Architecture

The end-to-end embedding and extraction pipeline is illustrated below:

![System Architecture](./lib/architecture.png)

---

## Proposed Methodology

The core concept of this method treats the target image as a **spectrogram** and embeds its time-domain representation into the high-frequency components of a carrier audio signal.

### Embedding Process

1. **Image to Signal Conversion (ISTFT):**  
   The secret target image is treated as a spectrogram. An **Inverse Short-Time Fourier Transform (ISTFT)** is applied to convert the image into a corresponding 1D time-domain signal.

   ![Target Image Spectrogram Representation](./lib/pout.tif(representation).png)

2. **Security via Key-Based Permutation:**  
   Both the sender and receiver share a numeric secret key. This key acts as a random seed to generate a pseudorandom permutation sequence, which is applied to the target signal to encrypt it prior to embedding.

3. **Audio Decomposition (DWT):**  
   A **Discrete Wavelet Transform (DWT)** is applied to the carrier audio wave to decompose it into frequency sub-bands and isolate its highest-frequency detail component.

   ![Discrete Wavelet Transform Decomposition](./lib/DWT.jpg)

4. **Embedding & Reconstruction (IDWT):**  
   The highest-frequency sub-band of the carrier audio is overwritten with the permuted target signal. Finally, an **Inverse Discrete Wavelet Transform (IDWT)** is performed to reconstruct the stego (encrypted) time-domain audio signal.

---

## Quantitative Comparison

To validate the effectiveness of the proposed method, it is benchmarked against conventional audio steganography techniques (LSB coding, Spread Spectrum coding, and Phase coding).

![Quantitative Comparison](./lib/quantitative_comparison.png)

---

## Software Requirements

- **MATLAB**

---

## References

### Research Papers
1. Najiya Thasneem, Renjith V Ravi. *"An Effective Technique for Hiding Image in Audio."* International Journal of Science and Research (IJSR), 2013.
2. Huynh Ba Dieu, Nguyen Xuan Huy. *"An Improved Technique for Hiding Data in Audio."* IEEE, 2014.
3. Kriti Saroha, Pradeep Kumar Singh. *"A Variant of LSB Steganography for Hiding Images in Audio."* International Journal of Computer Applications, December 2010.
4. Dalal N. Hmood, Khamael A. Khudhiar, Mohammed S. Altaei. *"A New Steganographic Method for Embedded Image in Audio File."*

### Textbooks
- Ingemar J. Cox. *"Digital Watermarking and Steganography."* 2008.