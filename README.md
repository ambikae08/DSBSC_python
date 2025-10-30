# DSBSC_python
---

## Aim

To write a program to perform **Double Sideband Suppressed Carrier (DSB-SC)** modulation and demodulation using Python, and study its spectral characteristics.

---

## Apparatus Required

**Software:** Python with NumPy, SciPy, and Matplotlib libraries

**Hardware:** Personal Computer

---

## Theory

Double Sideband Suppressed Carrier (DSB-SC) modulation is a type of amplitude modulation where the carrier is suppressed, and only the two sidebands (upper and lower) carry information.
The modulated signal is given by:



---

## Algorithm

1. **Define Parameters:**

   * Sampling frequency (Fs)
   * Time duration (T)
   * Carrier frequency (Fc)
   * Message frequency (Fm)
   * Amplitude (A)

2. **Generate Signals:**

   * Message signal → sinusoidal
   * Carrier signal → high-frequency sinusoidal

3. **DSB-SC Modulation:**

   * Multiply the message and carrier signals to obtain the modulated signal

4. **DSB-SC Demodulation:**

   * Multiply the modulated signal again by the carrier
   * Apply a Butterworth low-pass filter to recover the original message signal

5. **Visualization:**

   * Plot the message signal, carrier signal, DSB-SC modulated signal, and demodulated signal

---

## Python Code

```python
import numpy as np
import matplotlib.pyplot as plt

Am=2.5
Ac=5.0
fc=2370
fm=237
fs=23700
t=np.arange(0,2/fm,1/fs)

m=Am*np.cos(2*np.pi*fm*t)
c=Ac*np.cos(2*np.pi*fc*t)
eam=(Ac+Am*np.cos(2*np.pi*fm*t))*np.cos(2*np.pi*fc*t)

plt.subplot(3,1,1)
plt.plot(t,m)
plt.show()

plt.subplot(3,1,2)
plt.plot(t,c)
plt.show()

plt.subplot(3,1,3)
plt.plot(t,eam)
plt.show()
```

---

## Output

![WhatsApp Image 2025-10-30 at 08 25 24_725a18c9](https://github.com/user-attachments/assets/b50b8041-01d8-4c99-b3b2-5f0ee21b0771)


---

## Tabulation

![WhatsApp Image 2025-10-28 at 22 35 24_e934bd9b](https://github.com/user-attachments/assets/70ac23c7-ac3f-4d7a-befc-f2f9ab840d96)


---

## Result

Thus, the **DSB-SC-AM modulation and demodulation** were implemented using **Python (NumPy, SciPy, and Matplotlib)**, and their spectral characteristics were successfully studied.

---
