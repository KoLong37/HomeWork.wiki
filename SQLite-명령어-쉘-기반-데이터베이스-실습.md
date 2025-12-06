# 1. `sqlite3.exe` 실행
실행한 창의 오류인 `Connected to a transient in-memory database.` 이 오류의 뜻은 이는 현재 작업이 메모리 상에서만 이루어진다는 뜻이고 저장하지 않으면 사라진다는 의미입니다.
<img width="978" height="521" alt="스크린샷 2025-12-06 150530" src="https://github.com/user-attachments/assets/33638752-f22c-4d79-9663-b58e91ae2c13" />

---

# 2. `CREATE TABLE` 실행 및 `.table` 확인 화면
학과 정보를 저장할 `department` 테이블을 생성, 이후 `.table`이라는 명령어를 통해 테이블의 생성을 확인한다.
<img width="980" height="514" alt="스크린샷 2025-12-06 150607" src="https://github.com/user-attachments/assets/42b6077a-9b9f-4c99-9a24-a6de45df031b" />

---

# 3. `INSERT` 실행 및 `SELECT` 조회 결과 화면 (오류 메시지 포함)
생성된 `department` 테이블에 학과 정보를 입력합니다. 이미 존재하는 `departid`인 1을 사용하여 다시 입력을 시도해 보면 `Error: UNIQUE constraint failed: department.departid` 라는 오류를 내보냅니다.
<img width="986" height="520" alt="스크린샷 2025-12-06 150649" src="https://github.com/user-attachments/assets/e6a220a1-8262-41f5-8c3d-1c87ec4b5f42" />

---

# 4. `.save` 및 `.open` 실행 화면
1. 파일로 저장: 현재 메모리에 있는 데이터베이스를 파일로 저장합니다.
`.save univ`

2. 파일 불러오기: 저장된 데이터베이스 파일을 다시 엽니다.
`.open univ`
<img width="982" height="516" alt="스크린샷 2025-12-06 150808" src="https://github.com/user-attachments/assets/d83c6f6e-1e32-4bca-961b-8f35f4e60bf3" />

---

# 5. 소감
SQLite를 통해 SQL 명령어를 입력하고 결과를 확인하는 과정이 뭔가 새롭고 흥미로웠다. 테이블 생성, 데이터 삽입, 조회, 오류 처리, 파일 저장까지의 과정이 관계형 데이터베이스의 기본 구조와 동작 원리를 이해 할 수 있었다.