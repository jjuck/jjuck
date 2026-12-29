[← 프로필](../README.md)

# Current Measure

제품의 소비전류를 측정하고 합격/불합격을 판정하는 현장 검사 프로그램입니다. 소스 코드는 비공개입니다.

![데모](../assets/current-mes.gif)

[데모 영상(MP4)](../assets/current-mes.mp4) · 계측기와 SigmaStudio 응답은 시뮬레이션이고, 나머지는 실제 앱입니다.

## 문제

제품마다 계측기 값을 보고 판정하고, SigmaStudio(오디오 신호처리 칩 개발 도구) 다운로드를 실행하고, 결과를 따로 적어야 했습니다.

## 구조

```mermaid
flowchart LR
  A["작업자 화면<br>QR · S/N 스캔"] <-- "HTTP · WebSocket" --> B[FastAPI]
  B --> C[측정 서비스]
  C <-- 시리얼 통신 --> D[전류 계측기]
  C -- 디지털 제품 --> E[SigmaStudio 다운로드]
  C --> F[판정·CSV 기록]
```

## 설계 포인트

- 전류값이 연속으로 감지되면 제품이 연결된 것으로 보고 검사를 진행합니다.
- 제품 모드에 따라 다운로드 여부와 측정 전 대기 시간이 달라집니다.
- 진행 단계를 WebSocket으로 보내 작업자가 현재 상태를 바로 볼 수 있습니다.
