本地尺寸文字识别（OCR）资源
================================

本目录让 floor-plan-studio 的底图尺寸自动识别在浏览器本地运行，不上传底图。

来源与版本：
- tesseract.min.js、worker.min.js：tesseract.js 7.0.0（npm）
- tesseract-core-simd-lstm.wasm.js：tesseract.js-core 7.0.0（npm）
- lang/eng.traineddata.gz：@tesseract.js-data/eng 1.0.0，4.0.0_best_int
  https://cdn.jsdelivr.net/npm/@tesseract.js-data/eng@1.0.0/4.0.0_best_int/eng.traineddata.gz
  SHA-256: 45b4cb346724ac1774f1c36f42f182b887bcdb28ebe63e6fff90ac41f3fcff91

许可：
- tesseract.js：Apache-2.0，见 LICENSE-tesseract.js.txt
- tesseract.js-core：Apache-2.0，见 LICENSE-tesseract.js-core.txt
- Tesseract OCR 及训练数据：Apache-2.0，https://github.com/tesseract-ocr/tessdata_best
