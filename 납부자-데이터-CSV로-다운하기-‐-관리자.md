납부자 데이터 CSV로 다운하기 - 관리자

# PATH
`GET : /payment/csv`

# Request Header
사용자 인증을 위한 로그인시 발행되는 토큰을 입력합니다.
다만, **이 토큰을 가진 사용자는 "관리자" 계정이어야 합니다.**
```
{
  "Authorization": [사용자_토큰_값]
}
```

# Request params
`None`

# Request Body
`None`

# Response
**Example URL : {{baseURL}}/payment/csv
> Success : 200
```
"CSV 파일 다운"
```
> Fail : 500
```
"CSV 파일 생성 중 오류 발생"
```
> Fail : 500
```
"CSV 파일 다운로드 중 오류 발생"
```
> Fail : 500
```
"내부 서버 오류"
```





