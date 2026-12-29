[← 프로필](../README.md)

# log-csv-gather

여러 검사 PC의 CSV 로그를 Google Drive를 거쳐 관리 PC로 모으는 운영 도구입니다. 소스 코드는 비공개입니다.

![데모](../assets/log-csv-gather.gif)

[데모 영상(MP4)](../assets/log-csv-gather.mp4) · Google Drive와 작업 스케줄러는 모의 환경이고, 나머지는 실제 앱입니다.

## 문제

검사기마다 돌아다니며 USB로 로그를 복사했습니다. PC마다 폴더 구조가 달랐고 무엇을 옮겼는지 기록도 없었습니다.

## 구조

```mermaid
flowchart LR
  A[검사 CSV] --> B["현장 PC<br>업로더"]
  B --> C[(Google Drive)]
  C --> D["관리 PC<br>다운로더"]
  D --> E[통합 로그 폴더]
  F[Windows 작업 스케줄러] -. 주기 실행 .-> B
  F -. 주기 실행 .-> D
  B --- G[(PC별 SQLite 이력)]
  D --- G
```

## 설계 포인트

- 작성 중인 파일은 보류하고 안정된 파일만 올립니다.
- 처리 이력을 SQLite에 남겨 중복 전송을 막고 실패한 파일은 다시 시도합니다.
- 설정, 인증, 점검, 스케줄러 등록을 웹 화면 하나에서 처리합니다.
