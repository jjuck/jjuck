<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="JW LEE. 제조 현장의 검사와 계측을 자동화합니다.">
</picture>

계측기 연결부터 합격/불합격 판정, 로그 수집, 수율 분석까지 생산 현장에서 쓰는 검사 소프트웨어를 만듭니다.<br>
개인 프로젝트로는 AI 코딩 에이전트가 이전 작업을 이어받게 하는 오픈소스 도구를 개발합니다.

[포트폴리오](https://cuddly-sky-45f.notion.site/31f8d47454cf80b8ab64d28507289bce) · [Agent Context Substrate](https://github.com/jjuck/agent-context-substrate)

## 오픈소스

### [Agent Context Substrate](https://github.com/jjuck/agent-context-substrate)

AI 코딩 에이전트는 새 대화를 열 때마다 지난 맥락을 잃습니다. ACS는 Codex, Claude Code, Hermes의 대화 기록에서 결정 사항, 진행 상황, 근거를 뽑아 로컬에 저장하고 다음 작업에서 다시 찾게 해 줍니다.

<a href="https://github.com/jjuck/agent-context-substrate"><img src="assets/acs.gif" width="100%" alt="ACS가 이전 대화의 결정 사항과 다음 할 일을 복구하는 데모"></a>

`Python` `SQLite` `CLI` `MIT` · [사용 가이드](https://github.com/jjuck/agent-context-substrate/blob/HEAD/README.ko.md) · [대화형 아키텍처](https://jjuck.github.io/agent-context-substrate/site/)

## 현장 검사 시스템

검사하고, 모으고, 분석하는 단계를 각각 도구로 만들었습니다. 업무용 코드는 비공개이며 데모와 구조만 공개합니다.

```mermaid
flowchart LR
  A["RANC Auto Inspector<br>센서 출력 판정"] --> C["log-csv-gather<br>로그 수집"]
  B["Current Measure<br>소비전류 검사"] --> C
  D["기존 MIC 성능검사기"] --> C
  D -. "검사 CSV" .-> E["MIC Analysis Tool<br>수율·통계 분석"]
```

<table>
<tr>
<td width="50%"><a href="projects/ranc.md"><img src="assets/ranc.gif" alt="RANC Auto Inspector 데모"></a></td>
<td width="50%"><b><a href="projects/ranc.md">RANC Auto Inspector</a></b><br><br>측정 CSV가 생기면 값을 환산하고 합격/불합격을 판정해 대시보드에 바로 표시합니다. 데모 실측으로 파일 생성부터 표시까지 약 0.14초입니다.<br><br><code>Python</code> <code>FastAPI</code> <code>WebSocket</code></td>
</tr>
<tr>
<td><a href="projects/current-measure.md"><img src="assets/current-mes.gif" alt="Current Measure 데모"></a></td>
<td><b><a href="projects/current-measure.md">Current Measure</a></b><br><br>시리얼 번호를 스캔하면 제품 연결 감지, DSP(신호처리 칩) 프로그램 다운로드, 소비전류 측정, 판정, 기록까지 이어서 처리합니다.<br><br><code>Python</code> <code>Serial</code> <code>SigmaStudio</code></td>
</tr>
<tr>
<td><a href="projects/log-csv-gather.md"><img src="assets/log-csv-gather.gif" alt="log-csv-gather 데모"></a></td>
<td><b><a href="projects/log-csv-gather.md">log-csv-gather</a></b><br><br>검사 PC를 돌며 USB로 옮기던 로그를 Google Drive로 자동 수집합니다. 중복은 건너뛰고 충돌한 파일은 보존합니다.<br><br><code>Python</code> <code>Google Drive API</code> <code>SQLite</code></td>
</tr>
<tr>
<td colspan="2"><b><a href="projects/mic-analysis.md">MIC Analysis Tool</a></b><br><br>마이크 검사 CSV에서 최초·최종 수율, 주파수 응답과 왜율(FR/THD), 공정능력(Cpk)을 분석하고 엑셀 리포트를 만듭니다.<br><br><code>Next.js</code> <code>TypeScript</code> <code>FastAPI</code> <code>SQLite</code></td>
</tr>
</table>

## 주로 쓰는 기술

| 영역 | 기술 |
| --- | --- |
| 계측·설비 연동 | Python, 시리얼 통신, SigmaStudio 자동화 |
| 현장용 웹 도구 | FastAPI, WebSocket, Next.js, TypeScript |
| 데이터 | SQLite, CSV 파이프라인, 수율·Cpk 통계 |
| AI 에이전트 | Codex·Claude Code 플러그인, 맥락 검색과 복구 |
