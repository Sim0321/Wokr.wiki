### accessToken 디코딩
### 결과물
![image](https://user-images.githubusercontent.com/105590167/232347062-e62d5ffa-9cbb-48be-91dd-565f9cf4ec0c.png)
---
- 우리의 서비스가 사용하기 어렵다는 유저 피드백을 받음으로써 어떻게 하면 사용자가 한 눈에 알아볼 수 있을까 고민을 하다, 우리의 서비스는 Dashboard라는 한 컴포넌트에서 다 보여주고 있기 때문에, Tutorial 컴포넌트를 만들어 사용자에게 보여주기로 결정
- 사용자가 만약 회원가입 후 처음 로그인하는 것이라면 Tutorial 컴포넌트를 띄어주고, checkBox로 컴포넌트를 닫을 수 있다.
- 서버로부터 accesstoken에 데이터를 담아서 보낼테니 checkBox를 누르면 false를 다시 보내달라는 요청을 받았다.
- accessstoken을 어떻게 디코딩을 할까 고민하다. 각 컴포넌트에 있는 import 경로도 같이 리펙토링 하고자 ```craco```라이브러리를 사용하기로 결정.
```js
const [uid, setUid] = useState(null);
  const [accessToken, setAccessToken] = useState(
    localStorage.getItem('accesstoken')
  );

  useEffect(() => {
    const decodeToken = jwt_decode(accessToken);
    const extractedUid = decodeToken.userId;
    setUid(() => extractedUid);
  }, [accessToken]);

  const { data: userInfo } = useQuery(['userInfo'], () => GetUserInfo(uid), {
    enabled: !!uid,
  });
```
- useQuery를 이용해 서버와 데이터를 주고받는데 매개변수로 uid를 보내야 하는 상황이였고, uid에는 null이 들어가 에러가 뜨는 상황
- react-query 공식문서를 통해 알게되었지만, 3번째 인자로 옵션을 설정할 수 있는데 enabled를 이용해 비동기로 데이터 통신하는 것을 동기적으로 바꿔 해결했다.