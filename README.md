<div align="center">

# 💡 Week 07 · Uber Shader · Point Light · Normal Map

**라이팅 모델과 셰이더 변형**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 7주차 · 팀 프로젝트*

</div>

---

## 📖 소개

여러 라이팅 모델을 하나의 Uber Shader에서 매크로로 나눠 컴파일하고, Point Light와 노멀맵을 붙였습니다.

## 🙋 내가 맡은 부분

| | 기능 | 내용 |
|:---:|---|---|
| 🧪 | **셰이더** | Uber Shader, 매크로 변형 컴파일, 뷰포트별 Lighting Model 선택 |
| 💡 | **라이팅** | Lambert, Gouraud, Point Light(반경 와이어프레임) |
| 🗺️ | **노멀맵** | 탄젠트 계산, 머티리얼 패널(Normal Scale, Flip Y), MTL 확장(Ks/Ke/Ns/map_Bump) |

> 📂 **주요 파일:** `StaticMeshShader.hlsl`, `PointLightComponent.*`, `ObjImporter.cpp`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[뷰포트<br/>Lighting Model<br/>선택] --> B[셰이더 매크로<br/>정의]
    B --> C[Uber Shader<br/>변형 컴파일]
    D[Light 수집 ·<br/>상수 버퍼] --> E[픽셀 · 정점<br/>셰이딩<br/>Lambert /<br/>Gouraud]
    C --> E
    F[노멀맵 ·<br/>탄젠트] --> E
    E --> G[최종 색]
```

## 🚀 빌드 및 실행

```bat
SlnGenerator.bat
```

생성된 `Hitori.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀원 | 내 커밋 |
|---|:---:|
| PortalCube, minkyole, KoJunwon, minggong222 | 18개 (merge 제외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week7/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
