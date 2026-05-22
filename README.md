# VeloDash — 실내 사이클 앱

브라우저에서 바로 실행되는 실내 사이클 트래킹 앱입니다.

## 주요 기능

- **BLE CSC 센서 연결** — Web Bluetooth API로 케이던스(RPM) 실시간 측정
- **YouTube 동시 재생** — URL 입력만으로 유튜브 영상 임베드
- **케이던스 존 표시** — Zone 1~5 (워밍업 → 최대) 실시간 하이라이트
- **운동 통계** — 시간, 평균/최대 RPM, 칼로리 자동 계산
- **운동 기록 저장** — localStorage 기반 세션 저장 및 조회
- **풀스크린 모드** 지원

## 사용 방법

1. `index.html` 파일을 Chrome 브라우저에서 열기
2. YouTube URL 입력 후 영상 불러오기
3. BLE 연결 버튼으로 CSC 센서 페어링
4. 시작 버튼으로 운동 트래킹 시작

## 요구사항

- Chrome 브라우저 (Web Bluetooth API 지원)
- BLE CSC(Cycling Speed and Cadence) 센서 (선택사항)

## 기술 스택

- Vanilla HTML / CSS / JavaScript (빌드 도구 없음)
- Web Bluetooth API (BLE CSC 프로파일)
- YouTube IFrame API
- localStorage
