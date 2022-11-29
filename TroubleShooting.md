# ⚠️ 트러블 슈팅

## 📄 django.db.utils.OperationalError: no such table: users_user 에러

### Social Login 기능 구현 중<br>
python manage.py createsuperuser 과정에서<br>
$ django.db.utils.OperationalError: no such table: users_user가 발생했다.<br>

```
Traceback (most recent call last):
  File "C:\Users\donggeunim\Desktop\Sparta_BootCamp\Custom_to_Clothes_DLC\venv\lib\site-packages\django\db\backends\utils.py", line 89, in _execute
    return self.cursor.execute(sql, params)
  File "C:\Users\donggeunim\Desktop\Sparta_BootCamp\Custom_to_Clothes_DLC\venv\lib\site-packages\django\db\backends\sqlite3\base.py", line 357, in execute
    return Database.Cursor.execute(self, query, params)
sqlite3.OperationalError: no such table: user_user
```

해당 오류가 sqlite3 DB 내에 존재하지 않아서 발생 한 것이다.
## 해결 방안 (1)

1. migration 생성 `python manage.py makemigrations`
2. migrate 수행 `python manage.py migrate`

위와 같은 방안으로는 해결이 되지 않았다.

## 해결 방안 (2)

`python manage.py migrate --run-syncdb`

해당 명령어로 수행하니 createsuperuser가 실행되는 것을 확인 할 수 있었다!!

no such table 에러 시 해당 명령어로 해결을 하고 있었다.

# 📄 UserModel 커스텀 진행 중 Login 오류

자바스크립트 연동 도중 Login이 안되는 오류가 났었다.<br><br>
![Untitled (8)](https://user-images.githubusercontent.com/113073174/204427876-e41abc6e-9f55-49b5-8670-2dddf7edc518.png)

위와 같은 사진처럼 email로 로그인을 해야 하는데, Frontend 내에서 계속 에러가 나고 있었다.

계속 왜 Front에서 오류가 날까 코드에서 내가 문제가 있었나 싶었는데

포스트맨에서 로그인 기능을 찍어보니 username은 필수항목이라고 나왔었다!!

![image](https://user-images.githubusercontent.com/113073174/204427810-45638430-29ef-4ba2-a487-fd554194f32c.png)



```bash
USERNAME_FIELD = 'username' # username_field를 email로 변경
    REQUIRED_FIELDS = ['email']
```

해당과 같이 USERNAME_FIELD에서 문제가 있었다.

## 해결 방법

```bash
USERNAME_FIELD = 'email' # username_field를 email로 변경
    REQUIRED_FIELDS = []
```

해당과 같이 진행하니, 토큰 값도 나오고 로그인도 잘되는 결과가 나왔다!!

# 📄 Javascript console에 오류 log 뜨는 문제

![](https://velog.velcdn.com/images/marinred/post/070d619d-9a01-449b-933d-214ec34280d6/image.png)


Frontend 연동 중 console에 Uncaught TypeError: Cannot read properties of undefined(reading ‘fn’) 가 찍혀서 나왔다. 

나타난 오류메시지를 검색한 결과, 이 문제가 발생한 핵심적인 이유는 부트스트랩 스크립트는 **JQuery** 스크립트가 먼저 로드되어 있어야만 정상적으로 실행되는데, 내 HTML 파일에서는 JQuery 스크립트가 가장 마지막에 로드가 되어서 오류가 발생하였다것을 알 수 있었다.

script 순서 변경 전

![](https://velog.velcdn.com/images/marinred/post/233a5bfe-866a-4cdc-9c20-d8d7c961b874/image.png)


script 순서 변경 후

![](https://velog.velcdn.com/images/marinred/post/a7a6a518-95a7-49b2-92aa-d7fcb888fcd8/image.png)


script 순서 변경 후 console창

![](https://velog.velcdn.com/images/marinred/post/84c4804d-fb04-4b58-ae48-9fcc20e9c311/image.png)


jquery js를 최상단에 올려주면 에러가 발생하지 않고 찍어주는 로그만 나오는 것을 볼 수 있었다.<br>

<br>
# 📄 TypeError : ‘type’ object is not iterable 에러
<br><br>

## 장바구니 기능 구현 중

python [views.py](http://views.py) 에서 order목록의 데이터를 가져와야하는데 오류가 발생했다. 

```python
order = Order.objects.get(user=request.user)
```

## 원인

정보를 하나만 가져오기 위해서는 objects.get을 쓰면 되지만 여러개를 가져오게 하기 위해서는 filter를 사용해줘야 한다.

## 해결 방안

```python
order = Order.objects.filter(user=request.user)
```

get대신에 filter쓰면 끝.

권한 미지정에 따른 오류 에러 <br><br>

## 📄 백엔드 데이터를 프론트엔드 데이터로 가져오는 과정에서의 트러블슈팅

계속 권한이 없다는 오류가 발생했다. 분명히 헤더에 권한을 부여했는데 안됐다.

```python
const backend_base_url = "http://127.0.0.1:8000"
window.onload= () => {
  OrderList()
}

async function OrderList(){
    const response = await fetch(`http://127.0.0.1:8000/order/cart/`, {
        method: 'GET',
        headers:{
          "Authorization": "user_id"
        }
    })
    console.log(response)
    const data = await response.json();
    console.log(data)
}
```

## 원인

Autorization에 user_id를 적어줬다. 

## 해결 방안

```python
const backend_base_url = "http://127.0.0.1:8000"
window.onload= () => {
  OrderList()
}

async function OrderList(){
    const response = await fetch(`http://127.0.0.1:8000/order/cart/`, {
        method: 'GET',
        headers:{
          "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjY5NzIwMzA5LCJpYXQiOjE2NjkzNjAzMDksImp0aSI6ImUwZTY3YzMzMWQxNjRjMzA4M2Q4YmE4ZTYwOGYxZGFmIiwidXNlcl9pZCI6MSwidXNlcm5hbWUiOiJhZG1pbiJ9.8htiU9mp8ZH5JUqC4-GSAEG6EAaAm1OviUV8lkC2rZw"
        }
    })
    console.log(response)
    const data = await response.json();
    console.log(data)
```

user id 대신에 해싱된 Bearer + access 토큰 를 적어줌으로써 해결!

