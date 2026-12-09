<!-- Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=220&section=header&text=%EC%9C%A0%EC%A7%80%ED%9B%88&fontSize=70&fontAlignY=38&desc=Spring%20Boot%20%EB%B0%B1%EC%97%94%EB%93%9C%EC%99%80%20AI%20%EB%AA%A8%EB%8D%B8%20%EC%84%9C%EB%B9%99%EC%9D%84%20%ED%95%A8%EA%BB%98%20%EB%8B%A4%EB%A3%A8%EB%8A%94%20%EC%8B%A0%EC%9E%85%20%EB%B0%B1%EC%97%94%EB%93%9C%20%EA%B0%9C%EB%B0%9C%EC%9E%90&descAlignY=60&descSize=18&animation=fadeIn" width="100%"/>

<div align="center">

### 안녕하세요, 개발자 유지훈입니다 👋

<a href="https://app.notion.com/p/423d387376d280ffabb9cdb0327659b4" target="_blank"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white"/></a>

</div>

<br/>

## 🛠 Tech Stack

**Backend**<br/>
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>

**AI / ML**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=mediapipe&logoColor=white"/>

**AI Serving**<br/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white"/>

**Frontend**<br/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>

**Database & Tools**<br/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>

<br/>

## 📌 Projects

### 🥗 MealFit (밀핏) — AI 식단 관리 웹 서비스
> 냉장고 재고를 기반으로 AI가 하루 3끼 식단을 추천하고, 장보기 → 조리 → 섭취 기록까지 한 흐름으로 잇는 서비스 (6인 팀)

<a href="https://github.com/axioe/MEALFIT_DL_LLM"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white"/></a>
<a href="https://mealfitdl.duckdns.org"><img src="https://img.shields.io/badge/Live%20Service-4285F4?style=flat-square&logo=googlechrome&logoColor=white"/></a>

**내 역할 — 운동 자세 판별 AI · 운동 루틴 · 식단 도메인**
- **운동 자세 판별 모델 개발**: MediaPipe 관절 좌표로 41종 운동 · 167개 자세 조건을 판정하는 모델을 만들고, 1D-CNN · GRU · HGB · LogReg 중 운동별 최적 모델 선택 (외부 평가 평균 0.778)
- **모델 서빙 경량화**: 학습 모델을 ONNX로 변환해 서버는 onnxruntime + numpy만으로 추론
- **AI 서비스 전환**: Flask → FastAPI로 옮기면서 기존 API 계약 유지
- **운동 루틴**: 규칙 엔진 기반 루틴 생성 · 검증, 자세 판별 Spring API, 운동별 수행 기록
- 장보기 · 조리 · 레시피 · 식단 도메인 개발과 조리 이중 차감 방지

**사용 기술** `Spring Boot` `Java 21` `JPA` `PostgreSQL` `FastAPI` `TensorFlow` `MediaPipe` `ONNX Runtime` `Docker` `AWS`

<br/>

<!-- Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=footer" width="100%"/>
