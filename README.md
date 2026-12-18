## 🌱 News 🌱

- **2026** · Our manuscript introduces [SPPR-Net](#sppr-net) for detecting small floating targets in sea clutter.

### SPPR-Net

How can radar distinguish a weak target echo from reflections off the waves?

SPPR-Net processes four views of the same radar echo, each on its own time or frequency axis. During training, three branches learn to predict the fourth branch’s representation. At inference, the detector weighs all four views to produce a single score.

<img src="./sppr-net.svg" width="510" alt="SPPR-Net in PyTorch. Four encoder branches, 200,613 parameters at inference, and support for IPIX and SDRDSP2022." />
