# 시험·수행평가 안내판

시험과 수행평가 일정을 D-day 순서로 보여 주는 웹 안내판입니다.

| 파일 | 역할 |
|---|---|
| `index.html` | **학생용** 화면 (보기 전용) |
| `admin.html` | **선생님용** 게시 화면 (선생님 링크로 접속) |
| `config.js` | 구글 Apps Script 주소 설정 |
| `notices.js` | 연결 전 보여 주는 예시 일정 |
| `manifest.webmanifest`, `sw.js`, `icons/` | 휴대폰 홈 화면에 앱처럼 추가하기 |

일정은 구글 시트에, 첨부 사진·PDF는 구글 드라이브에 저장됩니다. (Google Apps Script 사용)
선생님이 게시하면 바로 학생 화면에 반영되고, 여러 선생님이 동시에 써도 서로 덮어쓰지 않습니다.

## 사용한 도구·출처
- 제작: Claude (AI)
- 데이터 저장: Google Sheets, Google Drive, Google Apps Script
- 글꼴: Noto Sans KR (Google Fonts, SIL Open Font License)
- 개인정보(학번·이름·연락처)는 저장하지 않습니다.
