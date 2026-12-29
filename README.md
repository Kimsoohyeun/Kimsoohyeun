# 안녕하세요, 김수현입니다 👋

**'왜?'와 '어떻게?'에 집중하는 로봇 엔지니어** · 로보틱스 / 피지컬 AI

<a href="https://kimsoohyeun.github.io/"><img src="assets/omniscan.webp" width="540" alt="Isaac Sim 시뮬레이션에서 노란 로봇팔이 기댄 상자 더미를 치워 한 줄로 세우는 장면"></a>

<a href="https://kimsoohyeun.github.io/"><img src="assets/btn-portfolio.svg" width="267" alt="포트폴리오 보기"></a>
<a href="https://pricey-jump-647.notion.site/Study-43fffff7e74381aba52de8c48347fc58"><img src="assets/btn-notion.svg" width="267" alt="공부 기록 (Notion)"></a>

---

### 🤖 About Me

로봇팔이 물체를 보고, 집고, 옮기는 시스템을 만듭니다. 시뮬레이션에서 먼저 시험하고 실물 로봇에서 다시 잽니다.<br>
점수가 좋게 나와도 정말 그렇게 움직였는지 기록과 영상으로 확인합니다.

- 📦 **[OmniScan](https://github.com/Kimsoohyeun/OmniScan)** (진행 중 · 2인 시작, 현재 단독): 겹친 상자를 두 로봇팔이 풀어 바코드를 읽는 셀. 붙은 상자를 먼저 밀어 떼어 내자 집기 성공이 **36% → 100%** (Isaac Sim). 지금은 실물 셀 준비 중
- 🦾 **[SO-101 Sim-to-Real](https://github.com/Kimsoohyeun/so101-sim2real-act)** (개인): 실물 시연 29개에 시뮬 시연 200개를 더하자 실물의 어려운 조건 성공이 **8/30 → 17/30**
- 🎯 **[RGB-D 6D 포즈와 잡기](https://github.com/Kimsoohyeun/rgbd-pose-grasp-mujoco)** (개인): 직접 구현한 ICP와 FoundationPose를 같은 100개 장면에서 비교. 잡기 성공 **ICP 93%, FoundationPose 96%** (MuJoCo)
- 🔌 **[USB 단자 불량 판별 장치](https://github.com/Kimsoohyeun/usb-yolo-inspection)** (미니프로젝트): 광센서, YOLO26, 아두이노 LED를 이은 실물 검사 장치
- 🚦 **[AI 4거리 교통경찰관](https://github.com/Kimsoohyeun/ai-traffic-police)** (4인 팀): 로봇팔 펌웨어, MQTT 브리지, 교차로 비전 담당. 통신이 2초 끊기면 팔이 스스로 길을 막음
- 🏅 **LG화학 입자 형태 분석 해커톤** (2022, 5인 팀): **176팀 중 7위**
- 🦆 **모두의연구소 DR4R** (참여 중): 모방학습과 강화학습 과정. 로봇은 [Microduck](https://github.com/pollen-robotics/microduck)을 사용
- 🏁 **Superb AI × BDAI 해커톤** (참가 예정): 2027년 1월 18일 시작
- 🎓 한국방송통신대학교 AI학과 (졸업예정)

<table>
  <tr>
    <td align="center"><a href="https://kimsoohyeun.github.io/#so101"><img src="assets/so101.webp" width="270" alt="실물 SO-101 로봇팔이 비스듬히 놓인 막대를 집어 옮기는 장면"></a></td>
    <td align="center"><a href="https://kimsoohyeun.github.io/#pose"><img src="assets/pose.webp" width="270" alt="MuJoCo 시뮬레이션에서 Franka 로봇팔이 추정한 자세로 상자를 집어 드는 장면"></a></td>
  </tr>
  <tr>
    <td align="center"><b>SO-101 · 실물</b><br>학습한 정책이 30° 돌린 막대를 집는 장면</td>
    <td align="center"><b>6D 포즈 · 시뮬레이션</b><br>추정한 자세로 상자를 집는 장면</td>
  </tr>
</table>

---

### 🛠️ Tech Stack

**로봇 · 시뮬레이션** (ROS 2, MoveIt 2, Nav2는 시뮬레이션 실습)<br>
![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-76B900?style=flat&logo=nvidia&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat)
![LeRobot](https://img.shields.io/badge/LeRobot_(ACT)-FFD21E?style=flat&logo=huggingface&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat&logo=ros&logoColor=white)
![MoveIt 2](https://img.shields.io/badge/MoveIt_2-4B5563?style=flat)
![Nav2](https://img.shields.io/badge/Nav2-4B5563?style=flat)

**비전 · 써 본 것**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat&logo=ultralytics&logoColor=white)
![Mask R-CNN](https://img.shields.io/badge/Mask_R--CNN-4B5563?style=flat)
![SAM 2](https://img.shields.io/badge/SAM_2-0467DF?style=flat&logo=meta&logoColor=white)
![FoundationPose](https://img.shields.io/badge/FoundationPose-76B900?style=flat&logo=nvidia&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat&logo=mediapipe&logoColor=white)
![MMDetection](https://img.shields.io/badge/MMDetection-4B5563?style=flat)
![Cascade Mask R-CNN](https://img.shields.io/badge/Cascade_Mask_R--CNN-4B5563?style=flat)
![YOLOX](https://img.shields.io/badge/YOLOX-4B5563?style=flat)
![Faster R-CNN](https://img.shields.io/badge/Faster_R--CNN-4B5563?style=flat)
![EfficientDet](https://img.shields.io/badge/EfficientDet-4B5563?style=flat)

**비전 · 공부한 것**<br>
![CNN 구조 (VGG, ResNet, SENet)](https://img.shields.io/badge/CNN_구조-VGG_·_ResNet_·_SENet-161F2A?style=flat)
![데이터 증강 (MixUp, CutMix, Mosaic)](https://img.shields.io/badge/데이터_증강-MixUp_·_CutMix_·_Mosaic-161F2A?style=flat)
![카메라 3D 탐지 (StreamPETR 논문)](https://img.shields.io/badge/카메라_3D_탐지-StreamPETR_논문-161F2A?style=flat)

**임베디드 · 개발**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat&logo=arduino&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat&logo=platformio&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

---

### 🧭 Now & Next

- 📍 로보틱스 / 피지컬 AI R&D 직무를 찾고 있습니다
- 🔧 OmniScan 실물 셀 준비: 3D 출력 부품 설계 확정, 조립 전
- 🧪 다음 과제: 시뮬레이션에서 확인한 동작을 실물에서 다시 재기

---

### 📫 Contact

[![Email](https://img.shields.io/badge/Email-gkgk133%40naver.com-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:gkgk133@naver.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-kimsoohyeun.github.io-181717?style=flat-square&logo=github&logoColor=white)](https://kimsoohyeun.github.io/)
[![Notion](https://img.shields.io/badge/Notion-Study-000000?style=flat-square&logo=notion&logoColor=white)](https://pricey-jump-647.notion.site/Study-43fffff7e74381aba52de8c48347fc58)
