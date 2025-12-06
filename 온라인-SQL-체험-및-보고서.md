# 1-1. 실습 환경
- 사이트: [SQL TEST](https://sqltest.net/)

# 1-2. 데이터베이스
- MySQL 5.6
<img width="300" height="59" alt="스크린샷 2025-12-06 160247" src="https://github.com/user-attachments/assets/70fdb0f8-6fcb-440c-a729-b5fd33ccfdc3" />

---

# 2. 실행결과

## A-1 구조확인

![alt](https://cdn.discordapp.com/attachments/596945157404885002/1446760173619249276/image.png?ex=693527e8&is=6933d668&hm=284ab7f06d495ed7529ecd9636d7ba4ee355949d317f026659ff1e79fa8313d1&)

## A-2 전체 조회
![alt](https://cdn.discordapp.com/attachments/596945157404885002/1446760398211780609/image.png?ex=6935281e&is=6933d69e&hm=de67c31dc042e0baf0abfbbfedd39d07f8690724754c7e93aa92a97aacaa9376&)

## B-1 데이터 입력 (INSERT)
![alt](https://cdn.discordapp.com/attachments/596945157404885002/1446760777284456453/image.png?ex=69352878&is=6933d6f8&hm=992330ee779c1ccaaa71d7439955a8817b3f1328b258737e546ca1ae607600f1&)

## B-2 데이터 수정 (UPDATE)
![alt](https://cdn.discordapp.com/attachments/596945157404885002/1446761057019236373/image.png?ex=693528bb&is=6933d73b&hm=186ded7943efd84293787f876e5e36d7d767a0a726667180014ec4f90a3ede4c&)

## B-3 데이터 조회 (SELECT 조건)
![alt](https://cdn.discordapp.com/attachments/596945157404885002/1446761401782632519/image.png?ex=6935290d&is=6933d78d&hm=1ea5c1f072c9edf7a9059df8a17096a400aa0276043b4557e7dca2e34cefd5a8&)

## B-4 데이터 삭제 (DELETE)
![alt](https://cdn.discordapp.com/attachments/596945157404885002/1446761863697268816/image.png?ex=6935297b&is=6933d7fb&hm=de00680ed48438967b67d0d5ae25bc1f101450f145b657610e3379204e248e8f&)

# 3. 개념 설명
### `관계 스키마`, `속성`의 차이점
- 관계 스키마: 테이블을 정의하는 전체적인 틀
- 속성: 그 틀을 구성하는 개별 항목(열)

### `DROP`, `DELETE`의 차이점
- DROP: 아예 테이블 자체를 제거하는 명령 즉, 테이블 구조, 데이터, 제약조건까지 모두 삭제
- DELETE: 테이블 안에 저장된 데이터만 골라 삭제하는 명령 즉, 테이블 구조는 유지 내부 값만 삭제