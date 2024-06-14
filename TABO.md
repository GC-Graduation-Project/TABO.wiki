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

| ID        | Name             | Email                |
|-----------|------------------|----------------------|
| 201735837 | Park-Chanbin(박찬빈) | parks4754@gmail.com  |
| 201833299 | Heo-Seoyoon(허서윤) | seoyoon130@naver.com |


## Technology stack

- Node.js
- Python
- Pytorch
- OpenCV
- Basic Pitch
- Mido
- YOLOv5
- Flutter

## Using Open Source

- Yolov5 ([https://github.com/ultralytics/yolov5](https://github.com/ultralytics/yolov5))



## 설치

```bash
pip install -r requirements.txt


