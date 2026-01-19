# 🚨 트러블 슈팅 로그 (Trouble Shooting)

개발하다 마주친 에러와 해결 방법을 기록합니다.
(Ctrl+F로 검색해서 찾아보세요!)

---

### [2026-01-XX] MySQL 연결 거부 에러 (작성자: 홍길동)
**증상:**
Spring Boot 실행 시 `Communications link failure` 에러 발생

**원인:**
Docker 컨테이너가 꺼져 있었음.

**해결 방법:**
터미널에 `docker start mysql-container` 입력하여 해결.

---