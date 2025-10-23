# 標準波形クラス解説

このページでは、8bit-music-lib に標準で含まれる波形クラスについて説明します
- [**SquareWave クラス**](https://github.com/neutrino-dot/8bit-music-lib/wiki/WaveGenerator#squarewave-%E3%82%AF%E3%83%A9%E3%82%B9)
- [**TriangleWave クラス**](https://github.com/neutrino-dot/8bit-music-lib/wiki/WaveGenerator#trianglewave-%E3%82%AF%E3%83%A9%E3%82%B9)
- [**NoiseWave クラス**](https://github.com/neutrino-dot/8bit-music-lib/wiki/WaveGenerator#noisewave-%E3%82%AF%E3%83%A9%E3%82%B9)
- [**DrumWave クラス**](https://github.com/neutrino-dot/8bit-music-lib/wiki/WaveGenerator#drumwave-%E3%82%AF%E3%83%A9%E3%82%B9)
- [**SineWave クラス(おまけ)**](https://github.com/neutrino-dot/8bit-music-lib/wiki/WaveGenerator#sinewave-%E3%82%AF%E3%83%A9%E3%82%B9%E3%81%8A%E3%81%BE%E3%81%91)

すべての波形クラスは `WaveGenerator` を継承しており、`Part` の `generator=` の部分に渡すことで曲に反映されます

---

## SquareWave クラス

矩形波を生成します。リードやアルペジオ向きです。

### 使用例

```python
part = m8.Part(
    melody=[(["C4"],1),(["D4"],1)],
    generator=m8.SquareWave(duty=0.5),
    volume=0.5
)
```

- `duty` : パルスがオンになる時間とオフになる時間の比率（0.0〜1.0、デフォルトは 0.5）


---

## TriangleWave クラス

三角波を生成します。ドラムや効果音（SE）向きです。

### 使用例

```python
part = m8.Part(
    melody=[(["C2"],1),(["D2"],1)],
    generator=m8.TriangleWave(),
    volume=0.5
)
```


---

## NoiseWave クラス

ランダムなノイズ波形を生成します。効果音やパーカッションに便利です。

### 使用例

```python
part = m8.Part(
    melody=[(["noise"],0.5),(["noise"],0.5),],
    generator=m8.NoiseWave(decay_rate=5.0),
    volume=0.5
)
```

- `decay_rate` : ノイズの減衰速度（大きいほど短く鳴る）(デフォルトは5.0)
- 音階に関しては何をいれても同じノイズが返ってくるので、入力しやすいものを入力してください

---

## DrumWave クラス

ドラム専用の波形クラスです。`kick`, `snare`, `hihat` の音に対応します。

### 使用例

```python
part = m8.Part(
    melody=[('kick',1), ('snare',1), ('hihat',1)],
    generator=m8.DrumWave(),
    volume=0.5
)
```

音階リストの代わりに`kick`,`snare`,`hihat`のいずれかの文字列を入力します

和音には対応していません

- kick : 三角波 + ノイズの短いアタック
- snare : ノイズ波形で短く減衰
- hihat : 高速ノイズでシャープな音

---


## SineWave クラス(おまけ)

滑らかな正弦波を生成します。

### 使用例

```python
part = m8.Part(
    melody=notes,
    generator=m8.SineWave(),
    volume=0.5
)
```