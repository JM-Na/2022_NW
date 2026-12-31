# 2022 네트워크 프로젝트 · Java 메신저

Java Swing과 TCP 소켓으로 만든 수업 팀 프로젝트입니다. [ChatServerObject.java](2022_NW-final/GUI/GUI/src/ChatServerObject.java)를 먼저 실행한 뒤 같은 PC에서 [Start.java](2022_NW-final/GUI/GUI/src/Start.java)를 실행하면 로그인 창이 열립니다. 두 프로그램 모두 `main` 메서드에서 시작합니다.

## 실행 준비

- JDK와 JSON.simple, MySQL JDBC 드라이버가 필요합니다. [GUI 소스 폴더](2022_NW-final/GUI/GUI/src)를 기준으로 서버와 클라이언트 클래스를 함께 준비합니다.
- 별도의 실습용 MySQL 데이터베이스를 준비합니다. [DBquery.sql](DBquery.sql)에서 사용자(`User`), 친구(`Friend`), 차단(`ban`) 테이블과 참조 관계를 확인하고 서버의 DB 연결 설정을 실습 환경에 맞춥니다.

친구 요청 기능은 별도 준비가 필요합니다. 서버는 `request` 테이블에 요청을 저장하고 수락하거나 거절할 때 삭제합니다. 루트의 SQL과 [최종 폴더의 SQL](2022_NW-final/DBquery.sql)에는 이 테이블의 생성문이 빠져 있습니다. 친구 요청까지 실행하려면 [요청 처리 코드](2022_NW-final/GUI/GUI/src/ChatServerObject.java#L212-L280)에 맞춰 테이블을 추가해야 합니다.

## 요청이 전달되는 과정

서버는 9000번 포트에서 연결을 기다립니다. 클라이언트는 로컬 호스트에 연결한 뒤 Java 객체 스트림을 열어 요청을 보냅니다. 서버는 요청 번호에 따라 로그인(`1`), 사용자 검색(`4`), 친구 요청(`5`), 수락·거절(`6`·`7`), 파일 전송(`16`) 등을 처리합니다.

화면에서 요청이 만들어지는 위치는 [로그인](2022_NW-final/GUI/GUI/src/LoginFrame.java), [친구 검색](2022_NW-final/GUI/GUI/src/SrchFrame.java), [채팅](2022_NW-final/GUI/GUI/src/ChatFrame.java) 순으로 살펴볼 수 있습니다.
