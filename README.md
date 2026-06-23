# Fourier Series（傅立葉級數）

## 七、問題描述（電力系統諧波分析）

工業中常用單相全控橋式整流帶阻感負載，直流側電感足夠大時，負載電流近似平直，但交流側輸入電流為週期性方波。

已知：

* 週期：T = 0.02 s
* 工頻：50 Hz
* 直流輸出電流：Id = 100 A

交流側輸入電流：

[
i(t)=
\begin{cases}
I_d,&0<t<T/2\
-I_d,&T/2<t<T
\end{cases}
]

基波角頻率：

[
\omega=\frac{2\pi}{T}=100\pi;rad/s
]

---

## 傅立葉級數展開

由於此波形為奇函數方波，因此：

[
a_0=0
]

[
a_n=0
]

[
b_n=
\begin{cases}
\frac{4I_d}{n\pi},&n=1,3,5,\cdots\
0,&n=2,4,6,\cdots
\end{cases}
]

因此傅立葉級數為：

[
i(t)=
\frac{4I_d}{\pi}
\left(
\sin\omega t
+\frac{1}{3}\sin3\omega t
+\frac{1}{5}\sin5\omega t
+\cdots
\right)
]

代入：

[
I_d=100A
]

可得：

[
i(t)=127.32\sin(100\pi t)
+42.44\sin(300\pi t)
+25.46\sin(500\pi t)
+\cdots
]

---

## Python 程式

```python
import numpy as np
import matplotlib.pyplot as plt

# 題目參數
Id = 100
T = 0.02
f = 1 / T
w = 2 * np.pi * f

# 顯示前15次諧波
N = 15

print("Fourier Series Harmonic Analysis")
print(f"Fundamental Frequency = {f} Hz")
print(f"Angular Frequency = {w:.2f} rad/s")

print("\nn\tFrequency(Hz)\tbn(A)")

for n in range(1, N + 1):
    if n % 2 == 1:
        bn = 4 * Id / (n * np.pi)
    else:
        bn = 0

    print(f"{n}\t{n*f:.0f}\t\t{bn:.2f}")

# 建立時間軸
t = np.linspace(0, T, 2000)

# 原始方波
square_wave = np.where(t < T/2, Id, -Id)

# 傅立葉重建
fourier = np.zeros_like(t)

for n in range(1, N + 1):
    if n % 2 == 1:
        bn = 4 * Id / (n * np.pi)
        fourier += bn * np.sin(n * w * t)

# 繪圖
plt.figure(figsize=(10, 5))

plt.plot(t, square_wave, label="Original Square Wave")
plt.plot(
    t,
    fourier,
    "--",
    label=f"Fourier Approximation ({N} Harmonics)"
)

plt.xlabel("Time (s)")
plt.ylabel("Current (A)")
plt.title("AC Input Current Fourier Series")
plt.grid(True)
plt.legend()

plt.show()
```

---

## 諧波分析結果

前幾次諧波：

| n  | 頻率(Hz) | bn(A)  |
| -- | ------ | ------ |
| 1  | 50     | 127.32 |
| 3  | 150    | 42.44  |
| 5  | 250    | 25.46  |
| 7  | 350    | 18.19  |
| 9  | 450    | 14.15  |
| 11 | 550    | 11.57  |
| 13 | 650    | 9.79   |
| 15 | 750    | 8.49   |

---

## 結論

1. 僅存在奇次諧波（1、3、5、7⋯）。
2. 偶次諧波為零。
3. 諧波幅值與階次成反比：

[
I_n=\frac{4I_d}{n\pi}
]

4. 基波頻率為 50 Hz。
5. 高次諧波會造成電流波形畸變、設備損耗增加及功率品質下降。

---

## GitHub Repository

Fourier Series Harmonic Analysis for Single-Phase Full-Controlled Bridge Rectifier Harmonic Study.
