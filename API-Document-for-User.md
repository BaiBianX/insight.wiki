项目 BaseURL：http://112.74.107.202

## 注册

```
path: /api/signup
method: post
params:

{
  "user": {
    "mobile": "13000000000", # 11 为数字，字符串
    "password": "password" # 6-16 位
  }
}

response:
{
  "user": {
    "id": 1,
    "mobile": "13000000000",
    "nickname": "普通用户", # 默认为 普通用户
    "gender": "male", # male/female
    "experience": ["经验", "人生"],
    "educations": [],
    "locations": [],
    "birthday": 1491835565, # default Time.now
    "created_at": "2017-03-30T17:54:20.163Z",
    "updated_at": "2017-03-30T17:54:20.163Z"
  }
}
```

## 登录

```
path: /api/signin
method: post
params:

{
  "session": {
    "mobile": "13000000000",
    "password": "password"
  }
}

response:
{
  "user": {
    "id": 1,
    "mobile": "13000000000",
    "nickname": "普通用户",
    "gender": "male", # male/female
    "experience": ["经验", "人生"],
    "educations": [],
    "locations": [],
    "birthday": 1491835565,
    "auth_token": "xxxx", # 用于验证
    "created_at": "2017-03-30T17:54:20.163Z",
    "updated_at": "2017-03-30T17:55:13.815Z"
  }
}
```

拿到 `auth_token` 之后需要在每次请求中放入 HTTP Header 中的 `Authorization` 字段，例如：

```
request.headers['Authorization'] = "Token token=#{auth_token}"
```

> 注意格式。

## 获取用户信息

example: http://112.74.107.202/api/users/1

```
path: /api/users/#{id}
method: get
params: id

response:
{
  "user": {
    "id": 1,
    "mobile": "13000000000",
    "gender": "male", # male/female
    "experience": ["经验", "人生"],
    "educations": [],
    "locations": [],
    "birthday": 1491835565,
    "nickname": "普通用户", # 默认为 普通用户
    "created_at": "2017-03-30T17:54:20.163Z",
    "updated_at": "2017-03-30T17:54:20.163Z"
  }
}
```

## 更新用户信息

```
path: /api/users/#{id}
method: PUT
params: 参数都是可选的，字段存在就会更新
{
  "user": {
    "mobile": "13000000000",
    "gender": "male", # male/female
    "experience": ["经验", "人生"],
    "educations": [],
    "locations": [],
    "nickname": "普通用户", # 默认为 普通用户
    "birthday": 1491835565 # Unix timestamp
  }
}


response:
{
  "user": {
    "id": 1,
    "mobile": "13000000000",
    "gender": "male", # male/female
    "experience": ["经验", "人生"],
    "educations": [],
    "locations": [],
    "nickname": "普通用户", # 默认为 普通用户
    "created_at": "2017-03-30T17:54:20.163Z",
    "updated_at": "2017-03-30T17:54:20.163Z"
  }
}
```