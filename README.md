# DSBSC-using-Python
# Aim:

To implement and analyze Double Sideband Suppressed Carrier (DSB-SC) modulation using Python’s NumPy and Matplotlib libraries.

# Apparatus Required:

Software: Python with NumPy and Matplotlib libraries
Hardware: Personal Computer

# Theory:

Double Sideband Suppressed Carrier (DSB-SC) is a type of amplitude modulation where the carrier signal is suppressed, and only the sidebands (which contain the information) are transmitted.

<img width="864" height="538" alt="image" src="https://github.com/user-attachments/assets/38453f40-70c0-4697-b347-10cc10c0db6c" />


<img width="815" height="471" alt="image" src="https://github.com/user-attachments/assets/47223c8c-4587-402f-8703-3dccd7d8c4e8" />

# PROGRAM:
```
import numpy as np
import matplotlib.pyplot as plt
Am = 4.2
Ac = 8.4
fm = 314
fc = 3140
fs = 31400
t = np.arange(0, 2/fm, 1/fs)
m = Am * np.cos(2 * np.pi * fm * t)
c = Ac * np.cos(2 * np.pi * fc * t)
s1 = (Ac + m) * np.cos(2 * np.pi * fc * t)
s2 = (Ac - m) * np.cos(2 * np.pi * fc * t)
s = s1 - s2
plt.figure(figsize=(10, 6))
plt.subplot(3,1,1)
plt.plot(t, m)
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.grid()
plt.subplot(3,1,2)
plt.plot(t, c)
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.grid()
plt.subplot(3,1,3)
plt.plot(t, s)
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.grid()
plt.tight_layout()
plt.show()
```
# OUTPUT WAVEFORM:

<img width="1282" height="729" alt="Screenshot 2025-11-18 105114" src="https://github.com/user-attachments/assets/a70df1e6-f68b-4c67-9261-5a9d1197e309" />


# TABULATION:

![dsbsc using py](https://github.com/user-attachments/assets/78578ba0-b234-465f-a1cc-199be3f33edb)


# RESULT:

Thus, Double Sideband Suppressed Carrier (DSB-SC) modulation was successfully implemented using Python’s NumPy and Matplotlib libraries, and the message, carrier, and modulated waveforms were plotted and analyzed.
