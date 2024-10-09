Error Code는 Http Status Code와 구분하기 위해 음수 4자리 수로 표현한다.
이때 1000의자리 단위로 에러의 종류를 구분한다.

general (1000 ~ -1999),  
resource (-2000 ~ -2999),  
validation (-3000 ~ -3999),  
third party (-4000 ~ -4999)  




# 400 Bad Request
## PaginationException(-3000)
## QueryParameterException(-3001)
## PathVariableException(-3002)

# 401 Unauthorized
## AuthTokenNotFound(-1000)
## AuthTokenExpired(-1001)
## RefreshTokenNotFound(-1002)
## RefreshTokenExpired(-1003)
## EmailNotFound(-2000)
## WrongPassword(-3003)
## TokenTypeException(-3004)
토큰 payload에 명시 되어 있는 Auth/Refresh 값과 요청한 토큰 사용 방식이 다를 때 발생하는 에러.
## JwtTokenParsingException(-3005)
Jwt 토큰을 파싱 하는데 실패하는 경우 발생하는 에러.

# 403 Forbidden

# 404 Not Found
## PageNotFoundException(-3100)
## MethodNotAllowdException(-3101)

# 500
## DataNotFoundException(-2001)
## FileReadFailedException(-2002)
## S3FileUploadException(-2003)
 