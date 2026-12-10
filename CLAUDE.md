# 1초 로드무비 (웹앱)

## 무엇을 하는 앱인가
- 아이폰에서 1초짜리 영상 클립을 여행 내내(며칠에 걸쳐) 24개 모은 뒤, 한 편의 영상(약 24초)으로 합쳐 주는 웹앱.
- 음악은 넣지 않는다. 사용자가 완성 영상을 사진 앱에 저장한 뒤 Edits 앱에서 음악을 넣는다.
- 사용자: 나와 아내 2명. 각자 자기 아이폰에서 따로 쓴다.

## 실행 환경
- 기기: iPhone 12, iOS Safari. 사파리에서 "홈 화면에 추가"한 상태(standalone)로 사용한다.
- 호스팅: GitHub Pages (정적 파일만, 서버 없음).
  - 저장소: https://github.com/42choi/roadmovie (브랜치 main)
  - 배포 주소: https://42choi.github.io/roadmovie/ (CNAME 없음)
- 내 PC: Windows, PowerShell. 로컬 폴더 `C:\Users\USER\Downloads\roadmovie` (origin = 위 저장소).
- 맥이 없다 → Safari 웹 인스펙터를 쓸 수 없다. 디버깅은 화면 안 로그 패널(예: ?debug=1일 때 eruda 로드)로 한다.

## 아이폰 합치기 주의점 (지우지 말 것)
- 클립마다 <video>를 새로 만들지 말 것. 아이폰은 재생기 수 한도가 있어 12번째쯤부터 화면이 안 나옴(소리만 나옴). 재생기 2개(pool)를 loadInto로 번갈아 재사용.
- 멈춤 감지는 currentTime이 아니라 requestVideoFrameCallback(실제 새 화면)으로 함. 시간은 흐르는데 화면이 안 나오는 경우가 있음.
- 합치기 중 MediaRecorder를 rec.start(timeslice)로 나눠 받지 말 것(v16에서 3번째 클립부터 멈춤).
- 합치기 중 MediaRecorder를 pause/resume 하지 말 것(아이폰에서 12~13번 반복하면 영상이 멈추고 소리만 녹화되는 것으로 의심).
- 완성 화면의 '진단' 줄: 클립별 새 화면 수(정상 25~30), x=못 읽음. 문제 보고 시 이 줄을 받을 것.
- canvas를 display:none으로 숨기지 말 것(captureStream 프레임이 멈출 수 있음).

## 반드시 지킬 원칙
- 영상·소리는 절대 외부로 전송하지 않는다. fetch/XHR/분석 도구 금지. 모든 처리는 기기 안에서.
- 클립은 IndexedDB(`roadclip` DB, `clips` 스토어)에 저장한다(ArrayBuffer + mime type). 홈 화면 앱으로 쓰면 iOS가 지우지 않는다.
  - DB 이름·스토어 구조를 바꾸면 이미 모아 둔 클립이 사라질 수 있으니, 바꾸기 전에 반드시 먼저 물어볼 것.
- 외부 라이브러리는 꼭 필요할 때만, 무거운 것(ffmpeg.wasm 등)은 피한다.
- 모든 UI 문구는 한국어.

## 현재 구현 (index.html + mp4-muxer.js)
- 촬영: getUserMedia(후면 카메라 기본, 마이크 켜기/끄기 토글) → MediaRecorder로 1.3초 녹화(REC_MS) → IndexedDB 저장, 썸네일 jpeg 저장.
  - 촬영 버튼(#shutter)의 녹화 진행 링(SVG)은 top/left 50% + transform으로 버튼 중앙 정렬.
- 카메라 앱으로 찍기(#camAppBtn → #camInput, accept=video/* capture=environment): 아이폰 기본 카메라가 열려 손떨림 보정된 영상을 찍음.
  가져올 때 길이를 읽어 가운데 1초의 시작 지점을 startAt으로 저장(imported: true). 합칠 때 clipStart(c)로 클립별 시작 지점을 씀(앱에서 찍은 클립은 SKIP).
  200MB 넘는 영상은 거부. 웹 카메라에는 손떨림 보정을 켤 방법이 없음.
- 클립 목록(#strip): 세로 모드는 8열 x 3줄 그리드(24칸). 가로 모드(@media orientation: landscape)는 헤더를 줄이고 가로 스크롤 한 줄로 바꿔 카메라 화면이 보이게 함.
- 합치기 방식 2가지($('startMake').onclick):
  - WebCodecs 방식(mergeWebCodecs, iOS 26+): requestVideoFrameCallback으로 클립의 화면마다 mediaTime 기준 시각을 붙여 VideoEncoder에 넣음(실시간 녹화가 아니라 시간이 정확함).
    날짜 장면은 화면을 한 장씩 만들어 넣음. 소리는 OfflineAudioContext로 영상과 같은 위치에 섞은 뒤 AudioEncoder(AAC, 48kHz 스테레오).
    Safari AudioEncoder가 AAC 설정값(description)을 틀리게 주는 버그가 있어 aacConfig()로 직접 만든 값을 씀.
    mp4-muxer.js(v5.2.2, MIT)는 저장소에 들어 있는 파일을 씀 — 외부 통신 없음.
  - 녹화 방식(mergeRecorder, iOS 26 미만): 아래 설명대로 canvas.captureStream + MediaRecorder.
- 녹화 방식 세부:
  - 각 클립을 <video>로 재생하며 canvas에 그리고, canvas.captureStream(30) + MediaRecorder로 다시 녹화.
  - 클립 앞 0.2초는 건너뛰고 1.0초만 사용(SKIP, SEG 상수).
  - 소리는 decodeAudioData로 미리 풀어서 AudioBufferSourceNode → MediaStreamDestination으로 섞음. AudioContext는 버튼 누른 순간 생성(iOS 제약).
  - 클립을 읽거나 재생하는 데 CLIP_TIMEOUT_MS(5초)를 넘기거나 손상된 클립은 건너뛰고, 완성 문구에 건너뛴 개수를 표시. 다 못 읽으면 실패 처리.
  - 24개가 다 안 모여도 확인창 후 지금 있는 클립만으로 합친다(clips.slice(0, TARGET)).
  - 맨 뒤에 날짜 장면(TITLE_MS = 4초): 검은 배경 + 2줄 텍스트
    1줄 `첫 클립 촬영 시각(YYYY.M.D HH:MM)`, 2줄 `~ 마지막 클립 촬영 시각`. 앞뒤 0.3초 페이드.
  - 날짜 장면은 매 프레임 다시 그리고, 오른쪽 아래 2px 점을 매 프레임 바꿔(markFrameChanged) 아이폰 인코더가 "변화 없는 구간"을 생략하지 않게 함. 이 장치를 없애면 날짜 장면이 녹화에서 사라지니 지우지 말 것.
- 화면 꺼짐 방지: Screen Wake Lock. Safari는 iOS 16.4+, 홈 화면 앱(standalone)은 iOS 18.4+에서만 동작. 합치기 시작 시 요청, 끝나면 해제, 합치기 중 화면이 돌아오면(visibilitychange) 다시 요청. 미지원 기기에서는 조용히 무시.
- 헤더 제목 옆에 APP_VERSION(예: v13)을 작게 표시 → 아이폰에서 새 버전이 반영됐는지 확인용.
- 결과는 Web Share API(navigator.share files)로 "비디오 저장". 미지원이면 다운로드 링크.
- 출력 비율: 세로 1080x1920 / 가로 1920x1080 선택, cover 방식으로 잘라 맞춤.

## 작업 이력 (최신이 위)
- v21: 카메라 앱 클립 썸네일이 안 보이던 문제 — seek만 하면 iOS가 화면을 안 그려서, 잠깐 재생 후 실제 화면(requestVideoFrameCallback)이 나오면 그림. 비어 있으면 다시 시도, 끝내 실패하면 📹 기본 썸네일
- v20: "📹 카메라 앱으로 찍기" 버튼 추가 — 웹 카메라(getUserMedia)는 손떨림 보정이 안 되어서, 아이폰 기본 카메라(<input capture>)로 찍어 가져오는 방법을 추가. 가져온 영상은 가운데 1초(startAt)를 사용
- v19: MediaRecorder로 만든 파일이 계속 중간에 멈춤(v17 진단: 클립 24개 모두 정상으로 그려지고 녹화기도 끝까지 live였는데도 멈춤) → WebCodecs 방식 추가.
  클립 화면마다 정확한 시각을 붙여 VideoEncoder(H.264)에 넣고, 소리는 OfflineAudioContext로 미리 섞어 AudioEncoder(AAC)로, mp4-muxer로 묶음.
  iOS 26 미만(AudioEncoder 없음)이면 예전 MediaRecorder 방식으로 자동 전환. 진단 줄에 어떤 방식이 쓰였는지 표시.
- v18: 아이폰에서 진단 줄이 안 보임 → 노란 글씨로 키우고, 완성 화면(오버레이) 스크롤 가능·미리보기 높이 50vh로
- v17: v16에서 오히려 3번째 클립부터 멈춤 → rec.start(1000)(나눠 받기)이 원인으로 보고 rec.start()로 되돌림, requestFrame 사용 중단
- v16: v15 후에도 13번째에서 멈춤 → 녹화 pause/resume 반복이 원인으로 보고 녹화를 끝까지 멈추지 않게 변경, 다음 클립을 SKIP 위치까지 미리 맞춰 둠(prepare), requestFrame으로 새 화면 직접 알림, 완성 화면에 진단 줄(클립별 화면 수·영상트랙 상태·녹화 크기) 표시
- v15: 합친 영상이 12번째 클립부터 화면이 멈추고 소리만 나던 문제 — 클립마다 <video>를 새로 만들던 것을 재생기 2개 재사용으로 변경, requestVideoFrameCallback으로 실제 새 화면이 나오는지 감지
- v14: 합친 영상이 중간부터 멈춘 화면으로 나오던 문제 대응 — 다 쓴 <video> 디코더 해제(releaseVideo), 재생 멈춤 감지(STALL_MS), 숨김 캔버스를 display:none 대신 화면 밖 투명 처리, 이전 결과 영상 URL 해제
- v13: 전체 점검 후 수정 — 클립 대기 시간 제한(멈춤 방지), 손상 클립 건너뛰기, 버전 표시, 날짜 장면 주석 정정
- 날짜 장면을 2줄(시작 시각 / ~ 종료 시각)로, 시:분 포함
- 날짜 장면 선명하게 고정, 녹화 생략 방지는 구석 픽셀로 분리, 길이 4초
- 날짜 장면이 녹화에서 빠지던 문제 수정(매 프레임 다시 그리기)
- 합친 영상 맨 뒤에 촬영 기간 날짜 장면 추가 (처음엔 맨 앞이었다가 맨 뒤로 옮김)
- 가로 모드에서도 촬영 화면이 보이도록 레이아웃 조정
- 촬영 버튼 녹화 링 중앙 정렬 수정
- Wake Lock 추가

## 남은 일 / 알려진 문제
- (선택) 합치기 중 다른 앱으로 갔다 오면 그 사이가 멈춘 화면으로 녹화될 수 있음 — 지금은 안내 문구로만 대응.
- 아이폰 캐시: 새 버전이 안 보이면 홈 화면 앱 완전 종료 후 재실행, 그래도 안 되면 아이콘 삭제 후 Safari에서 다시 "홈 화면에 추가". 헤더의 버전 번호로 확인.

## 작업 방식
- 세션 시작 시 먼저 `git pull`로 GitHub와 맞추고 `git status`, `git log --oneline -5`로 상태를 확인할 것.
- 기능 하나씩 고치고, 바꿀 때마다 아이폰에서 직접 확인할 수 있게 무엇을 테스트하면 되는지 짧게 알려 줄 것.
- 고친 뒤에는 "커밋+push 할까요?"라고 묻고, 사용자가 원하면 커밋+push. push 후 1~2분 뒤 GitHub Pages에 반영됨.
- 아이폰 테스트 안내에는 항상 "홈 화면 앱을 완전히 종료 후 재실행(안 바뀌면 아이콘 삭제 후 다시 추가)"을 포함할 것.
- 아이폰 Safari에서 안 되는 API는 쓰기 전에 지원 여부를 확인하고, 안 되면 대안을 쓸 것.
- 사용자는 개발자가 아니다. git 명령을 직접 하라고 할 때는 PowerShell에 그대로 붙여 넣을 수 있게 한 줄씩 알려 줄 것.
- index.html을 고칠 때마다 APP_VERSION을 하나 올리고(v13 → v14), 테스트 안내에 "제목 옆 버전이 vNN인지 확인"을 넣을 것.
- 커밋 메시지는 한국어로.
