# 마피아 AI 사회자

4~8인 오프라인 마피아 게임용 웹 앱. 노트북 1대(전광판·TTS·BGM) + 스마트폰 4~8대(컨트롤러).

- `index.html` 하나로 동작 (빌드 불필요)
- 로컬/시뮬레이션 모드: 설정 없이 가상 플레이어·봇으로 혼자 테스트
- Firebase 모드: 설정에 Firebase Config 저장 → PIN 클릭으로 초대 링크 복사 → 폰으로 접속

## 주소
- 진행자(노트북): https://bu-room.github.io/mafia/
- 플레이어(폰) 입장: https://bu-room.github.io/mafia/join/
- 별도 설정 없이 P2P(PeerJS 공용 서버)로 연결됩니다. Firebase를 쓰려면 `config.js`에 웹 설정을 넣으세요.
