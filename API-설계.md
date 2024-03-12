## 의사 - <문창호>
- 회원<br>
`POST v2/doctors/signup` - 회원가입 <br>
~~`GET v2/doctors/email/verify/{code}` - 이메일 인증~~ <br>
`POST v2/doctors/login` - 이메일 로그인 <br>
`DELETE v2/doctors` - 회원탈퇴 <br>

## 환자 - <문창호>
- 회원<br>
`POST v2/patients/signup` - 회원가입 <br>
~~`GET v2/patients/email/verify/{code}` - 이메일 인증~~ <br>
`POST v2/patients/login` - 이메일 로그인 <br>
`DELETE v2/patients/` - 회원탈퇴 <br>

## 코드 - <이대영>
`GET v2/code-doctors` - 코드 번호 발급(의사) <br>
`DELETE v2/code-doctors` - 코드 번호 지우기(의사) <br>
`POST v2/code-patients` - 코드 연결(환자) <br>
`DELETE v2/code-patients` - 코드 연결 해제(환자) <br>

## 예약 - <강경민>
- `POST v2/reservations` - 예약 하기
- `PUT v2/reservations` - 예약 변경
- `DELETE v2/reservations` - 예약 취소
- `GET v2/reservations` - 예약 조회

## 진단 - <강경민>
- `POST v2/diagnosis` - 진단 하기
- `PUT v2//diagnosis` - 진단 수정
- `DELETE v2/diagnosis` - 진단 삭제
- ☆`GET v2/diagnosis` - 전체 진단 조회
- ☆`GET v2/diagnosis/{patientId}` - 특정 환자 진단 조회

## 처방 - <이대영>
- `POST v2/prescription` - 처방 하기
- `PUT v2/prescription` - 처방 수정
- `DELETE v2/prescription` - 처방 삭제
- ☆`GET v2/prescription` - 전체 처방 조회
- ☆`GET v2/prescription{patientId}` - 특정 환자 처방 조회  

## 일기 - <문창호>
- `POST v2/diaries` - 일기 작성
- `PUT v2/diaries/{diaryId}` - 일기 수정
- `DELETE v2/diaries/{diaryId}` - 일기 삭제
- `GET v2/diaries` - 전체 일기 조회 (public 전체)
- `GET v2/diaries/{diaryId}` - 특정 일기 조회
- `GET v2/diaries/special` 의사가 본인 환자 일기 조회

## 약 - <강경민>
- 약 등록 (JAVA)
- `GET v2/medicines?name=알프람` - 약 조회 (약 이름)

## 좋아요 - <문창호>
- `GET v2/wishes/{diaryId}` 좋아요 등록
- `DELETE v2/wishes/{diaryId}` 좋아요 삭제


