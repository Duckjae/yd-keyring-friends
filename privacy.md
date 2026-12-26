# 영동고 키링 친구들 — 개인정보 처리 안내

영동고 키링 친구들(영키친)은 실명 · 연락처 · 이메일 같은 정보를 요구하지 않습니다. 다만 순위 · 친구 채팅 · 영동의 숲 · 신고 · 기록 백업을 쓰면, 아래에 적은 정보가 영키친 서버(Google Apps Script와 구글 시트)에 저장됩니다.

- **게임 순위 · 친구 채팅**: 순위에 올린 닉네임과 기록, 채팅에 쓴 이름과 글, 컴퓨터를 구분하는 임의의 번호가 저장됩니다.
- **영동의 숲**: 직접 정한 이름, 집과 눈사람의 모양 · 문구, 집 안 꾸미기와 초대 목록, 산책하며 나눈 대화가 저장되고 다른 이용자에게 보일 수 있습니다. 산책 위치와 집 안에서 한 말은 잠깐만 쓰고, 신고된 말이 아니면 기록으로 남기지 않습니다. 도어락 번호는 알아볼 수 없게 바꾸어 저장합니다.
- **기록 백업**: 얻은 친구, 게임 점수와 기록, 사용 시간, 친구들이 걸은 거리가 고유 번호의 지문(원래 번호를 알 수 없게 바꾼 값)과 함께 저장됩니다. 설정 › 기타에서 끌 수 있습니다.
- **신고**: 신고하면 신고한 글과 글쓴이 이름, 고른 이유, 신고한 컴퓨터를 구분하는 지문(원래 번호를 알 수 없게 바꾼 값)이 저장되고 관리자만 봅니다. 집 안에서 한 말도 신고하면 그 말은 기록에 남습니다.
- 사용자가 직접 적은 대사, 메모, 바로 가기 사이트, 디데이, 설정 값은 **사용자 컴퓨터 안에만** 저장됩니다.
- 화면 내용(대사·그림) 업데이트를 확인하려고 이 저장소(github.com/Duckjae/yd-keyring-friends)의 공개 파일을 내려받습니다. 이때 개인정보는 보내지 않습니다.
- **날씨**: 영키친 서버(Google Apps Script)가 기상청 공공데이터에서 받아 둔 정해진 지역의 날씨를 받아 옵니다. 사용자 정보는 보내지 않습니다.
- **시간표**: 선생님이 직접 로그인하면 영동고 시간표 알리미(tt.ydhs.bid)에서 본인의 시간표를 받아 옵니다. 비밀번호는 저장하지 않으며, 로그인 후 받은 입장권(토큰)만 사용자 컴퓨터에 보관합니다. 이 정보는 학교 시간표 서버에만 쓰입니다.
- **쿨메신저**: 같은 컴퓨터에서 실행 중인 쿨메신저 화면의 이름·내선·접속 표시를 읽어 보여 줍니다. 쪽지·채팅 내용은 읽지 않으며, 읽은 정보는 어디로도 보내지 않습니다.
- **리로스쿨 · DBpia**: 로그인하면 학교 리로스쿨(yd.riroschool.kr)과 DBpia에서 자료를 받아 화면에 보여 줍니다. 로그인 정보는 저장을 선택했을 때만 Windows 보안 저장소로 암호화해 사용자 컴퓨터에 보관합니다. 리로스쿨에서 받은 학생 자료는 영키친 서버로 보내지 않습니다.
- 광고, 분석 도구, 결제 기능이 없습니다.

문의: 영동고등학교 (서울특별시 강남구 선릉로 742)

---

# Yeongdong Keyring Friends — Privacy Policy

Yeongdong Keyring Friends does not ask for real names, contact details or email. If you use rankings, chat, Yeongdong Forest, reports or record backup, the data below is stored on the app's server (Google Apps Script and Google Sheets).
- Rankings and chat: the nickname, scores and messages you submit, and a random ID that tells computers apart.
- Yeongdong Forest: the name you choose, your house, snowmen and their captions, room layout, invitations and walk conversations; other users may see them. Walking positions and words said inside houses are used briefly and not recorded unless reported. Door codes are stored only in hashed form.
- Record backup: friends collected, game scores and records, running time and distance walked, stored with a hash of your ID. It can be turned off in Settings.
- Reports: the reported content, its author's nickname, the chosen reason and a hash identifying the reporting computer are stored and seen only by the administrator. Words said inside a house are recorded only if someone reports them.
- Lines, memos, shortcuts, D-days and settings stay on the user's computer.
- Public content-update files are downloaded from this repository; no personal data is sent.
- Weather: the forecast for one fixed area, taken from the Korea Meteorological Administration, is fetched from the app's server. No user data is sent.
- Timetable: when a teacher signs in, their own timetable is fetched from the school timetable server (tt.ydhs.bid). Passwords are never stored; only the sign-in token is kept on the computer.
- CoolMessenger: names, extensions and online status are read from the CoolMessenger window on the same computer. Message contents are not read, and nothing is sent anywhere.
- RiroSchool and DBpia: after sign-in, data is fetched from those services and shown on screen. Sign-in details are kept only if you choose to save them, encrypted with Windows secure storage on your computer. Student data from RiroSchool is not sent to the app's server.
- No ads, analytics or payments.
