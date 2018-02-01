# **TagTalk WAS url 문서**
* [url 문서](https://github.com/Crazy0416/WasServer/wiki)
* [API 문서](https://github.com/Crazy0416/WasServer/wiki/API-%EB%AC%B8%EC%84%9C)

# URL 문서
> 페이지 response url

## Index 페이지
### HTTP Request Header
| <center>HTTP Header<center> | <center>Value<center> |
| :-------- | :--------: |
| Method | GET |
| URI Path | / |



## popTag 페이지
### HTTP Request Header
|  <center>HTTP Header</center> |  <center>Value</center> |
|:--------|:--------:|
| Method | GET |
| URI Path | /popTag  |



## login 페이지
### HTTP Request Header
|  <center>HTTP Header</center> |  <center>Value</center> |
|:--------|:--------:|
| Method | GET |
| URI Path | /users/login |



## register 페이지
### HTTP Request Header
|  <center>HTTP Header</center> |  <center>Value</center> |
|:--------|:--------:|
| Method | GET |
| URI Path | /users/register |



## userProfile 페이지
### HTTP Request Header
|  <center>HTTP Header</center> |  <center>Value</center> |
|:--------|:--------:|
| Method | GET |
| URI Path | /users/userProfile/:uid |
<pre>
※ uid : 유저 아이디
</pre>



## chatroom 페이지
### HTTP Request Header
|  <center>HTTP Header</center> |  <center>Value</center> |
|:--------|:--------:|
| Method | GET |
| URI Path | /chatroom /tag/:tag |
<pre>
※ tag: 채팅 방 이름
</pre>




