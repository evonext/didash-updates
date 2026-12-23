Модель распознавания русской речи для голосового управления DiDash. Скачивается машиной один раз.

- Исходная модель: GigaAM v3 CTC, Sber (salute-developers/GigaAM), лицензия MIT, см. `GigaAM-LICENSE.txt`
- 8-битная ONNX-версия: k2-fsa/sherpa-onnx (2025-12-16), переведена в формат ORT (ONNX Runtime 1.20)
- `gigaam-v3-ctc-int8.ort.part0…2` склеиваются по порядку в один файл: 225 075 248 байт, SHA-256 `6f812c8b0a7d311e5f9c6e49331cd48505085c87cc94a7c7346ec05bac7b81eb`

`voice-*.ddv` — recorded answers of the voice control (six voices, 601 phrases each), made with Supertonic 3 (MIT, Supertonic-LICENSE.txt).
DiDash downloads only the chosen one and checks its SHA-256.
