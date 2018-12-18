<Activity 패키지> : 액티비티 모아놓은 패키지
- AddPositionActivity : AddQuest에서 구글맵으로 위치정보 추가
- AddQuest : 퀘스트 추가 화면
- ChatRoom : 채팅방 화면
- InAppPayment : 포인트 충전 화면
- LoginActivity : 로그인 화면 (카카오, 관리자)
- MainActivity : 메인 화면
로그인 직후 진입, 왼쪽에 슬라이드 메뉴 있음
- ModifyUserInfo : 개인 정보 수정 화면
- QuestResult : 퀘스트 파기 / 완료 양방 합의시 서버 알림으로 띄워야함 (미구현)
- ViewQuest : 퀘스트 상세보기

<JSON 패키지> : JSON 스트링 관련된 클래스
- JSONArrayParser : JSONParser 안돌아가서 직접 파서 하나 짰음
- JSONSendTask : Query 클래스로부터 JSON Object 생성해서
서버로 전송하는 메소드들 구현함

<Queries 패키지> : JSONSendTask에서 전송할 내용들
- ChatQuery : 채팅 전송시 사용 목적(미구현)
- LoginQuery  : 로그인 시 id, 닉네임, 이미지 파일 경로 전송 목적
- PointQuery : 포인트 갱신, 포인트 조회 목적
- Query : 추상클래스, 이 클래스를 상속받은 객체만 JSONSendTask에서 사용할 수 있음
- QuestQuery : 퀘스트 정보 전송 목적
<그 외>
- BitmapMaker : 카카오 프로필 사진 정사각형으로 자르는 목적
- GlobalApplication : 로그인 유지 목적
- GPSInformation : 위치정보 권한 얻고 기기로부터 사용자 좌표 얻어오는 클래스
- KakakoSdkAdapter : 로그인 할때 필요했던거같은데 쓰고 있는지 모르겠음
- QuestEntryView : 메인 화면에서 퀘스트들 화면에 infalte
