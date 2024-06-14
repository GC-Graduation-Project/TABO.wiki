# 🎵 타브 악보 변환 시스템

> 가천대학교 소프트웨어학과 졸업작품 (2024)  
> 지도교수 : 최재영 교수님

## 개요

우리의 프로젝트는 타브 악보 변환 시스템으로, YOLOv5를 사용한 악보 인식, basic-pitch를 통한 오디오 음정 감지, mido를 이용한 MIDI 파일 처리를 통해 시각적 및 음성 입력에서 정확하고 읽기 쉬운 타브 악보를 생성할 수 있는 애플리케이션입니다.

## 기능

- **악보 인식**: YOLOv5를 사용하여 이미지 악보를 인식하고 처리합니다.
- **음원 인식**: basic-pitch와 mido를 통해 음원 인식을 수행합니다.
- **악보 변환**: 인식된 결과를 토대로 Vextab을 통해 타브 악보 변환 후 이미지 출력을 수행합니다.

## Collaborators

| ID        | Name             | Email                | Role                |
|-----------|------------------|----------------------|----------------------|
| 201935075 | Yang-JunHyoung(양준형) | yangkun053@gachon.ac.kr | Sheet Recognition  |
| 201935113 | Lee-HanSeul(이한슬) | parks4754@gmail.com  | Music Recognition  |
| 201935125 | Jung-GyuWon(정규원) | kcc0520@gachon.ac.kr  | Sheet Recognition  |
| 202135563 | Lee-EunSeo(이은서) | silverl@gachon.ac.kr | Music Recognition  |

## Technology stack

- Python
- Pytorch
- OpenCV
- Basic Pitch
- Mido
- YOLOv5
- Pypeteer

## How it works
<img width="2101" alt="image" src="https://github.com/GC-Graduation-Project/LOGIC/assets/118448112/62a79c38-7f0f-4c48-8300-ad28e5c17663">


## Using Open Source

- Yolov5 ([https://github.com/ultralytics/yolov5](https://github.com/ultralytics/yolov5))
- mido ([https://github.com/mido/mido](https://github.com/mido/mido))
- basic-pitch ([https://github.com/spotify/basic-pitch](https://github.com/spotify/basic-pitch))
- vextab (https://github.com/0xfe/vextab)


## Installation

```bash
pip install -r requirements.txt
pip install pyppeteer // not work install pyppeteer in requirements.txt
```
## Launch
```bash
python main.py --source [your_music_sheet_image_file]
```

## Usage
<details>
  <summary>Sheet Recognition</summary>
  <!-- 내용 -->
</details>

<details>
  <summary>Music Recognition</summary>
  <!-- 내용 -->
</details>

# **📦Data**
## **Deepscore V2**
https://tuggeluk.github.io/deepscores/
<div align=center>
<img src="https://i.ibb.co/bRrkP1T/Untitled-4.png">
</div>

```
# Example code
.
|-- deepscores_test.json
|-- deepscores_train.json
|-- images
|   |-- image1.png
|   |-- image2.png
|   `-- ...
|-- instance
|   |-- image1.png
|   |-- image2.png
|   `-- ...
|-- segmentation
|   |-- image1.png
|   |-- image2.png
|   `-- ...
|-- deepscores_test.json
`-- deepscores_train.json
```

<br></br>

# **🔑Modeling**
<div align=center>
<img src="https://i.ibb.co/vkDJhww/Untitled-1.png">
</div>

## **1. Model**
### **Yolo v7**
https://github.com/WongKinYiu/yolov7

## **2. Pre-processing**
> dataset을 그대로 학습시킬 경우 불필요한 정보가 많아 전처리 과정이 필요했습니다.
<div align=center>
<img src="https://i.ibb.co/y4MbcVB/2023-02-08-155421.png" height=70% width=70%>
</div>

악상기호와 음표만 남기기 위해 오선지의 위치 정보만 저장한 후 삭제합니다.
이후 악보를 이진화하여 필요한 정보만 추출한 후 학습시킵니다.

## **3. Post-processing**
> model의 prediction을 기반으로 연주할 때 필요한 정보를 계산합니다.

<div align=center>
<img src="https://i.ibb.co/XtzXBp7/2023-02-08-155311.png" height=70% width=70%>
</div>

- conversion from yolo: 정규화된 bbox 좌표를 일반 악보 좌표로 변환합니다.
- merge bbox: 한 음표나 기호를 여러번 예측했다면 하나로 합칩니다.
- noise removal: 예측 결과의 noise를 제거합니다.
- beat detection: 음표의 박자 정보를 계산합니다.
- measure calculation: 음표가 몇번째 마디에 속해있는지 계산합니다.
- pitch detection: 계이름을 반환합니다.
- SFN(Sharp Flat Natural) detection: 조표를 적용합니다.

## **4. Conversion to MusicXML**
> post processing 결과를 MusicXML 형식으로 변환합니다.
<div align=center>
<img src="https://i.ibb.co/HD0bBVT/2023-02-08-155532.png" height=70% width=70%>
</div>

<br></br>
