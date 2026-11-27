# 2022 네트워크 프로젝트 · Java 메신저

Java Swing 클라이언트와 TCP 소켓 서버로 만든 수업 팀 프로젝트입니다. 로그인한 사용자가 친구를 검색하고 요청을 주고받는 과정과 채팅 메시지가 전달되는 과정을 살펴볼 수 있습니다.

## 실행 흐름

1. [ChatServerObject.java](2022_NW-final/GUI/GUI/src/ChatServerObject.java)의 `main`이 9000번 포트에서 연결을 받습니다. 서버는 요청 번호에 따라 로그인, 친구 요청, 파일 전송 등을 분기합니다.
2. 같은 머신에서 [Start.java](2022_NW-final/GUI/GUI/src/Start.java)를 실행하면 로컬 호스트의 9000번 포트에 연결하고 로그인 창을 엽니다. 클라이언트와 서버는 Java 객체 스트림을 사용합니다.
3. [GUI 소스](2022_NW-final/GUI/GUI/src)에서 로그인과 친구 목록, 채팅 화면을 볼 수 있습니다. [DBquery.sql](DBquery.sql)에는 사용자·친구·차단 테이블 정의가 있습니다.

로컬 실행에는 JDK, 소스에서 사용하는 JSON.simple 및 JDBC 드라이버, 서버가 접근할 수 있는 데이터베이스가 필요합니다. 서버를 시작하기 전에 DB 연결 설정을 본인의 실습 환경에 맞추세요.
