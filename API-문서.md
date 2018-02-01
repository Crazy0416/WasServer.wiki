# **TagTalk WAS, Auth Server url 문서**
* [url 문서](https://github.com/Crazy0416/WasServer/wiki)
* [API 문서](https://github.com/Crazy0416/WasServer/wiki/API-%EB%AC%B8%EC%84%9C)

# API 문서
> ### 서버 API 문서

## 도메인
| <center>Server<center> | <center>Domain<center> |
| :-------- | :-------- |
| WAServer | localhost:3030 |
| Auth Server | localhost:3000 |


## 로그인
### HTTP Request Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :--------: |
| Domain | (Auth Server) |
| Method | POST |
| URI Path | /auth/local |

### HTTP Request Body
| <center>Body Key<center> | <center>Value<center> | <center>Format<center> | <center>comment<center> |
| :-------- | :-------- | :-------- | :-------- |
| uid | (유저 아이디) | String | 유저 아이디 |
| password | (유저 패스워드) | String | 유저 패스워드 |

***

### HTTP Response Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Content-Type | application/json |
| Access-Control-Allow-Origin | * |
| Access-Control-Allow-Headers | origin, x-requested-with, content-type, accept |

### HTTP Response Body
| <center>Body Key<center> | <center>Value<center> | <center>Format<center> | <center>comment<center> |
| :-------- | :-------- | :-------- | :-------- |
| success | true or false | boolean | 성공 여부 |
| data | {} | Object | 요청에 대한 응답 메세지 |
| uid | (유저 아이디) | String | 유저 아이디 |
| email | (유저 이메일) | String | 유저 이메일 |
| token | (토큰) | String | 엑세스 토큰 값 |
> example
```
{
   success: true,
   data: {
      uid: "홍길동",
      email: "test@test.com",
      token: "(엑세스 토큰 값)"
   }
}
```

## 로그아웃
### HTTP Request Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Domain | (WasServer) |
| Method | GET |
| URI Path | /users/logout |

### HTTP Request Body
> Nothing

***

### HTTP Response Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Content-Type | application/json |

### HTTP Response Body
| <center>Body Key<center> | <center>Value<center> | <center>Format<center> | <center>comment<center> |
| :-------- | :-------- | :-------- | :-------- |
| success | true or false | boolean | 성공 여부 |
| message | <메세지 내용> | String | 요청에 대한 응답 메세지 |

> example
```
{
   success: true,
   message: "로그아웃 완료!!"
}
```

## 회원가입
### HTTP Request Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Domain | (Auth Server) |
| Method | POST |
| URI Path | /auth/register |

### HTTP Request Body
| <center>Body Key<center> | <center>Value<center> |
| :-------- | :--------: |
| uid | (유저 아이디) | String | 유저 아이디 |
| password | (유저 패스워드) | String | 유저 패스워드 |
| password2 | (유저 패스워드) | String | password와 같은지 확인용 |
| email | (유저 이메일) | String | 유저 이메일 |
| age | (나이) | Number | 유저 나이 |
| gender | male or female | String | 성별 |

***

### HTTP Response Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Content-Type | application/json |
| Access-Control-Allow-Origin | * |
| Access-Control-Allow-Headers | origin, x-requested-with, content-type, accept |

### HTTP Response Body
| <center>Body Key<center> | <center>Value<center> | <center>Format<center> | <center>comment<center> |
| :-------- | :-------- | :-------- | :-------- |
| success | true or false | boolean | 성공 여부 |
| data | {} | Object | 요청에 대한 응답 메세지 |
| uid | (유저 아이디) | String | 유저 아이디 |
| email | (유저 이메일) | String | 유저 이메일 |
| gender | male or female | String | 성별 |
| age | (나이) | Number | 나이 |
| token | (토큰) | String | 엑세스 토큰 값 |
> example
```
{
   success: true,
   data: {
      uid: "홍길동",
      email: "test@test.com",
      gender: male,
      age: "25",
      token: "(엑세스 토큰 값)"
   }
}
```

## 인기 검색어 리스트 받기
### HTTP Request Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Domain | (Auth Server) |
| Method | POST |
| URI Path | /popTag/hotlist |

### HTTP Request Body
> Nothing
***

### HTTP Response Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :-------- |
| Content-Type | application/json; charset=utf-8 |

### HTTP Response Body
| <center>Body Key<center> | <center>Value<center> | <center>Format<center> | <center>comment<center> |
| :-------- | :-------- | :-------- | :-------- |
| _ | [] | Array | 인기 검색어 배열 |
| _ | {} | Object | 인기 검색어 객체 |
| name | (인기검색어) | String | 인기 검색어 |
| value | (가중치 값) | Number | 인기 검색어 가중치 값 |


> example
```
[
   {
      name: "인기방1",
      value: 50
   },
   {
      name: "인기방2",
      value: 39
   }, 
   ...
]
```