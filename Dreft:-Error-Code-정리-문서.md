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

# 403 Forbidden
## 

# 404 Not Found
## PageNotFoundException(-3100)
## MethodNotAllowdException(-3101)

# 500

 