# 안녕하세요, 김수현입니다 👋

**시뮬레이션과 현실의 차이를 좁히는 로봇 엔지니어** · 로보틱스 / 피지컬 AI R&D 지원

<a href="https://kimsoohyeun.github.io/"><img src="assets/omniscan.webp" width="540" alt="Isaac Sim 시뮬레이션에서 노란 로봇팔이 기댄 상자 더미를 치워 한 줄로 세우는 장면"></a>

[![포트폴리오](https://img.shields.io/badge/포트폴리오_보기-F2B705?style=for-the-badge&logo=github&logoColor=111820)](https://kimsoohyeun.github.io/)
[![공부 기록](https://img.shields.io/badge/공부_기록-111820?style=for-the-badge&logo=notion&logoColor=white)](https://pricey-jump-647.notion.site/Study-43fffff7e74381aba52de8c48347fc58)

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

**로봇 · 시뮬레이션**<br>
![Isaac Sim](https://img.shields.io/badge/Isaac_Sim-76B900?style=flat&logo=nvidia&logoColor=white)
![MuJoCo](https://img.shields.io/badge/MuJoCo-1F6FEB?style=flat)
![LeRobot](https://img.shields.io/badge/LeRobot_(ACT)-FFD21E?style=flat&logo=huggingface&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat&logo=ros&logoColor=white)
![MoveIt 2](https://img.shields.io/badge/MoveIt_2-4B5563?style=flat)
![Nav2](https://img.shields.io/badge/Nav2-4B5563?style=flat)

**비전 · 학습**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat&logo=ultralytics&logoColor=white)
![Mask R-CNN](https://img.shields.io/badge/Mask_R--CNN-4B5563?style=flat)
![SAM 2](https://img.shields.io/badge/SAM_2-0467DF?style=flat&logo=meta&logoColor=white)
![FoundationPose](https://img.shields.io/badge/FoundationPose-76B900?style=flat&logo=nvidia&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat&logo=mediapipe&logoColor=white)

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

### 📚 Study Notes

잘된 결과와 함께 실패한 이유도 적어 둡니다. 로봇 실습은 Isaac Sim 시뮬레이션에서 했습니다. 주제를 누르면 노트로 이동합니다.

| 주제 | 해 본 것 |
|---|---|
| 👀 [물체 인식](https://pricey-jump-647.notion.site/p/II-2-II-3-YOLO-43fffff7e74381858184ff2d27fe5404) | 합성 이미지 600장으로 YOLO 학습. 검증 mAP50은 0.999였지만 새 장면에서 오탐이 나와 3D 위치로 걸러 냄 |
| ✋ [로봇팔로 집기](https://pricey-jump-647.notion.site/p/II-5-43fffff7e7438173bcecf1c559e5cfdb) | 충돌 모양, 손가락 힘, 마찰 등 다섯 가지 원인을 고쳐 바나나와 머그를 들어 올림 |
| 🗺️ [창고 자율주행](https://pricey-jump-647.notion.site/p/III-3-III-4-AMCL-Nav2-43fffff7e74381a4bd73fd757de2e4cc) | 라이다로 만든 지도 위에서 AMCL과 Nav2로 목표 3곳에 모두 도착 |
| ⚡ [ROS 2 영상 전송](https://pricey-jump-647.notion.site/p/4-CPU-22-2-3-43fffff7e7438114ab31f9ca59a8576f) | 노드를 한 프로세스에 넣고 복사를 없애 CPU 사용률 22% → 2.3% |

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
