# Kyu model

[ENG](#eng) · [RU](#ru)

![ONNX](https://img.shields.io/badge/format-ONNX-005CED)
![fp16](https://img.shields.io/badge/precision-fp16-76B900)
![scale](https://img.shields.io/badge/scale-2%C3%97-f2a900)
![license](https://img.shields.io/badge/license-MIT-3DA639)

## ENG

**Grainkyu v2** is a family of 2× ONNX models for anime upscaling, with crisp linework, fine detail, and natural-looking texture.

### Choosing a version

The models add subtle grain to give the image a more natural look, avoiding overly smooth, plastic-like surfaces. Each version offers a different balance of grain, quality, and speed.

- **Grainkyu v2** — the main model, focused on maximum quality and detail.
- **Grainkyu v2 Soft** — nearly the same sharpness, with less grain. A good choice for anime that already has pronounced grain in the source.
- **Grainkyu v2 Speed** — quality close to v2 on a more compact architecture. Runs noticeably faster, making 4K anime playback more accessible on less powerful hardware.

**Experimental ultra-light models for MacBook on M5:**

- **Grainkyu_Restore_v1_1x** — lightweight 1× model for sharper lines in the source image. Intended to be used together with **Grainkyu_v1_Mac** for cleaner lines and greater sharpness.
- **Grainkyu_v1_Mac** — 2× model for real-time video processing on M5 chips. Trained via distillation from **Grainkyu_v2**.

### Files and specifications

| Model | File | Size | Parameters |
|---|---|---|---|
| **[Grainkyu v2](https://github.com/delacokka/Kyu-model/releases/download/v2/Grainkyu_v2.onnx)** | `models/Grainkyu_v2.onnx` | 1.90 MB | 970,672 |
| **[Grainkyu v2 Soft](https://github.com/delacokka/Kyu-model/releases/download/v2/Grainkyu_v2_soft.onnx)** | `models/Grainkyu_v2_soft.onnx` | 1.88 MB | 970,672 |
| **[Grainkyu v2 Speed](https://github.com/delacokka/Kyu-model/releases/download/v2/Grainkyu_v2_speed.onnx)** | `models/Grainkyu_v2_speed.onnx` | 0.70 MB | 358,800 |
| **[Grainkyu_Restore_v1_1x](https://github.com/delacokka/Kyu-model/releases/download/v1-mac/Grainkyu_Restore_v1_1x.onnx)** | `models/Grainkyu_Restore_v1_1x.onnx`<br>`models/Grainkyu_Restore_v1_CoreML.zip` | 21.1 KB | 10,428 |
| **[Grainkyu_v1_Mac](https://github.com/delacokka/Kyu-model/releases/download/v1-mac/Grainkyu_v1_Mac.onnx)** | `models/Grainkyu_v1_Mac.onnx`<br>`models/Grainkyu_v1_Mac_CoreML.zip` | 214.9 KB | 108,472 |

| Property | Value |
|---|---|
| Format | ONNX, float16 input and output |
| Scale | ×2 |
| Input | RGB, NCHW, `float16`, values in `[0, 1]`; H and W must be even; v2 requires batch size 1 |
| Output | RGB, NCHW, `float16`, ×2 in each spatial dimension |

### Examples

The [`examples/`](examples/) directory contains frames from various anime processed by all three models, alongside the originals and bicubic upscales. Examples are grouped by anime title: `orig.png` is the source frame, `bicubic.png` is the bicubic upscale, and `Grainkyu_v2*.png` are the model outputs.

#### Detail crops

Each comparison below shows the same 320×320 crop from a 1920×1080 frame, upscaled to 640×640. Model outputs are shown without further resizing; `Bicubic ×2` uses standard bicubic interpolation (Pillow BICUBIC).

In these frames, v2 and Soft have similar edge clarity, with differences more apparent in grain and texture. Speed retains a similar overall look, although fine details sometimes differ from the main model.

**Face: eyes, hair, ribbons**

![Face comparison](examples/comparisons/compare_face.png)

**Carved stone and moss**

![Stone comparison](examples/comparisons/compare_detail_stone.png)

**Beard, fabric, and necklace**

![Fabric comparison](examples/comparisons/compare_detail_fabric.png)

### Performance

NVIDIA GeForce RTX 3070 8 GB (driver 610.62), Windows 11, TensorRT 11.2.1.2, FP16.

#### Video processing, 1920×1080 → 3840×2160

| Model | RTX 3070 | M5 |
|---|---|---|
| **Grainkyu v2** | **42.41 FPS** | — |
| **Grainkyu v2 Soft** | **42.41 FPS** | — |
| **Grainkyu v2 Speed** | **73.63 FPS** | — |
| **Grainkyu_Restore_v1_1x** | — | **305.6 FPS / 3.28 ms** |
| **Grainkyu_v1_Mac** | — | **97.3 FPS / 10.30 ms** |
| **Restore+Grainkyu_v1_Mac** | — | **88.5 FPS / 11.32 ms** |

#### Inference only

Full-frame model inference, excluding video encoding.

| Model | Input → output | RTX 3070 | M5 |
|---|---|---|---|
| Grainkyu v2 | 1080p → 4K | 42.41 FPS / 23.6 ms | 15.5 FPS / 64.54 ms |
| Grainkyu v2 Soft | 1080p → 4K | 42.41 FPS / 23.6 ms | 15.5 FPS / 64.54 ms |
| Grainkyu v2 Speed | 1080p → 4K | 92.60 FPS / 10.8 ms | 36.0 FPS / 27.76 ms |
| Grainkyu_Restore_v1_1x | 1080p → 1080p | 1261 FPS / 0.79 ms | 1050 FPS / 0.95 ms |
| Grainkyu_v1_Mac | 1080p → 4K | 248 FPS / 4.03 ms | 145.2 FPS / 6.89 ms |
| Restore+Grainkyu_v1_Mac | 1080p → 4K | 222 FPS / 4.50 ms | — |

M5 measurements were made with [Kyu-CoreML-ANE](https://github.com/delacokka/Kyu-CoreML-ANE).

### License

MIT — see [LICENSE](LICENSE).

---

## RU

**Grainkyu v2** — линейка 2× ONNX-моделей для апскейла аниме: чёткие линии, мелкие детали и естественная фактура.

### Какую версию выбрать

Модели добавляют лёгкое зерно, чтобы изображение выглядело естественнее — без чрезмерно гладких, «пластиковых» поверхностей. Версии различаются количеством зерна и балансом качества и скорости.

- **Grainkyu v2** — основная версия с приоритетом на максимальное качество и детализацию.
- **Grainkyu v2 Soft** — почти та же резкость, но меньше зерна. Хороший выбор для аниме с выраженной зернистостью исходника.
- **Grainkyu v2 Speed** — качество, близкое к v2, на более компактной архитектуре. Заметно ускоряет обработку и делает просмотр аниме в 4K доступнее на менее мощном железе.

**Экспериментальные сверхлёгкие модели для MacBook на чипах M5:**

- **Grainkyu_Restore_v1_1x** — лёгкая 1× модель, предназначенная для более чётких линий исходного изображения. Предполагается использовать её в связке с **Grainkyu_v1_Mac** для более чётких линий и большей резкости.
- **Grainkyu_v1_Mac** — 2× модель для обработки видео в реальном времени на чипах M5. Обучена на дистилляции **Grainkyu_v2**.

### Файлы и характеристики

| Модель | Файл | Размер | Параметров |
|---|---|---|---|
| **[Grainkyu v2](https://github.com/delacokka/Kyu-model/releases/download/v2/Grainkyu_v2.onnx)** | `models/Grainkyu_v2.onnx` | 1.90 МБ | 970 672 |
| **[Grainkyu v2 Soft](https://github.com/delacokka/Kyu-model/releases/download/v2/Grainkyu_v2_soft.onnx)** | `models/Grainkyu_v2_soft.onnx` | 1.88 МБ | 970 672 |
| **[Grainkyu v2 Speed](https://github.com/delacokka/Kyu-model/releases/download/v2/Grainkyu_v2_speed.onnx)** | `models/Grainkyu_v2_speed.onnx` | 0.70 МБ | 358 800 |
| **[Grainkyu_Restore_v1_1x](https://github.com/delacokka/Kyu-model/releases/download/v1-mac/Grainkyu_Restore_v1_1x.onnx)** | `models/Grainkyu_Restore_v1_1x.onnx`<br>`models/Grainkyu_Restore_v1_CoreML.zip` | 21.1 КБ | 10 428 |
| **[Grainkyu_v1_Mac](https://github.com/delacokka/Kyu-model/releases/download/v1-mac/Grainkyu_v1_Mac.onnx)** | `models/Grainkyu_v1_Mac.onnx`<br>`models/Grainkyu_v1_Mac_CoreML.zip` | 214.9 КБ | 108 472 |

| Характеристика | Значение |
|---|---|
| Формат | ONNX, float16 на входе и выходе |
| Масштаб | ×2 |
| Вход | RGB, NCHW, `float16`, значения `[0, 1]`; H и W — чётные; у v2 batch = 1 |
| Выход | RGB, NCHW, `float16`, ×2 по каждой стороне |

### Примеры

В [`examples/`](examples/) собраны примеры обработки кадров из разных аниме всеми тремя моделями, а также исходники и бикубический апскейл. Примеры сгруппированы по названию аниме: `orig.png` — исходный кадр, `bicubic.png` — бикубическое увеличение, `Grainkyu_v2*.png` — результаты моделей.

#### Фрагменты

В каждом сравнении ниже — один и тот же фрагмент 320×320 из кадра 1920×1080, увеличенный до 640×640. Результаты моделей показаны без дополнительного масштабирования; `Bicubic ×2` — обычная бикубическая интерполяция (Pillow BICUBIC).

На этих кадрах v2 и Soft близки по чёткости контуров: различия заметнее в зерне и фактуре. Speed сохраняет близкий характер изображения, хотя мелкие детали местами отличаются от основной версии.

**Лицо: глаза, линии волос, ленты**

![Лицо](examples/comparisons/compare_face.png)

**Каменная резьба и мох**

![Камень](examples/comparisons/compare_detail_stone.png)

**Борода, ткань, ожерелье**

![Ткань](examples/comparisons/compare_detail_fabric.png)

### Производительность

NVIDIA GeForce RTX 3070 8 ГБ (драйвер 610.62), Windows 11, TensorRT 11.2.1.2, FP16.

#### Обработка видео 1920×1080 → 3840×2160

| Модель | RTX 3070 | M5 |
|---|---|---|
| **Grainkyu v2** | **42.41 FPS** | — |
| **Grainkyu v2 Soft** | **42.41 FPS** | — |
| **Grainkyu v2 Speed** | **73.63 FPS** | — |
| **Grainkyu_Restore_v1_1x** | — | **305.6 FPS / 3.28 мс** |
| **Grainkyu_v1_Mac** | — | **97.3 FPS / 10.30 мс** |
| **Restore+Grainkyu_v1_Mac** | — | **88.5 FPS / 11.32 мс** |

#### Только инференс

Время работы модели на полном кадре, без кодирования видео.

| Модель | Вход → выход | RTX 3070 | M5 |
|---|---|---|---|
| Grainkyu v2 | 1080p → 4K | 42.41 FPS / 23.6 мс | 15.5 FPS / 64.54 мс |
| Grainkyu v2 Soft | 1080p → 4K | 42.41 FPS / 23.6 мс | 15.5 FPS / 64.54 мс |
| Grainkyu v2 Speed | 1080p → 4K | 92.60 FPS / 10.8 мс | 36.0 FPS / 27.76 мс |
| Grainkyu_Restore_v1_1x | 1080p → 1080p | 1261 FPS / 0.79 мс | 1050 FPS / 0.95 мс |
| Grainkyu_v1_Mac | 1080p → 4K | 248 FPS / 4.03 мс | 145.2 FPS / 6.89 мс |
| Restore+Grainkyu_v1_Mac | 1080p → 4K | 222 FPS / 4.50 мс | — |

Замеры на M5 выполнены с помощью [Kyu-CoreML-ANE](https://github.com/delacokka/Kyu-CoreML-ANE).

### Лицензия

MIT — см. [LICENSE](LICENSE).
