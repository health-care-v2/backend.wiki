## 의사
- 회원<br>
`POST v2/doctors/users/signup` - 회원가입 <br>
`GET v2/doctors/users/email/verify/{code}` - 이메일 인증 <br>
`POST v2/doctors/users/email/login` - 이메일 로그인 <br>
`DELETE v2/doctors/users` - 회원탈퇴 <br>


- 코드<br>
`GET v2/doctors/code` - 코드 번호 발급 <br>
`DELETE v2/doctors/code` - 코드 번호 지우기 <br>

## 환자
- 회원<br>
`POST v2/patients/users/signup` - 회원가입 <br>
`GET v2/patients/users/email/verify/{code}` - 이메일 인증 <br>
`POST v2/patients/users/email/login` - 이메일 로그인 <br>
`DELETE v2/patients/users` - 회원탈퇴 <br>

## 코드<br>
- `POST v2/patients/code` - 코드 연결 <br>
- `DELETE v2/patients/code` - 코드 연결 해제 <br>

## 예약<br>
- `POST v2/patients/reservations` - 예약 하기
- `PUT v2/patients/reservations` - 예약 변경
- `DELETE v2/patients/reservations` - 예약 취소
- `GET v2/patients/reservations` - 예약 조회

## 진단
- `POST v2/doctors/diagnosis` - 진단 하기
- `PUT v2/doctors/diagnosis` - 진단 수정
- `DELETE v2/doctors/diagnosis` - 진단 삭제
- ☆`GET v2/doctors/diagnosis` - 전체 진단 조회
- ☆`GET v2/doctors/diagnosis/{patientId}` - 특정 환자 진단 조회

## 처방
- `POST v2/doctors/prescription` - 처방 하기
- `PUT v2/doctors/prescription` - 처방 수정
- `DELETE v2/doctors/prescription` - 처방 삭제
- ☆`GET v2/doctors/prescription` - 전체 처방 조회
- ☆`GET v2/doctors/prescription{patientId}` - 특정 환자 처방 조회  

## 일기
- `POST v2/patients/diaries` - 일기 작성
- `PUT v2/patients/diaries` - 일기 수정
- `DELETE v2/patients/diaries` - 일기 삭제
- `GET v2/patients/diaries` - 전체 일기 조회 (public 전체)
- `GET v2/doctors/diaries` 의사가 본인 환자 일기 조회

## 약
- 약 등록 (JAVA)
- `GET v2/medicines?name=알프람` - 약 조회 (약 이름)

## 좋아요 
- `GET v2/patients/wishes` 좋아요 등록
- `DELETE v2/patients/wishes` 좋아요 삭제


