### 유효성 검사
- 기존에는 사용자가 해당 페이지에 들어가면 에러메세지가 바로 보였다. 
- 이러한 UX는 사용자에게 제촉을 하는 것 처럼 보인다고 한다, 어떠한 서비스에도 들어가자마자 에러메시지가 뜨는 경우는 없다고 판단해 버튼을 누르면 에러메세지가 뜨게 수정하기로 했다. <br/>
![image](https://user-images.githubusercontent.com/105590167/227927344-061581e0-4d57-48e1-8abf-a294a77690f8.png) <br/>
---
### 결과물
![WOKR-Chrome-2023-04-17-07-36-58](https://user-images.githubusercontent.com/105590167/232346843-4a668609-69a4-4480-ab93-46c93bc5c291.gif)
---
- 코드를 보면 현재 유효성 검사, 에러메시지를 상태관리를 하고 있는데 이는 너무 복잡하고 코드의 추적이 어렵다고 판단했다. <br/>
```js
const email = userInfo.email;
  const regemail =
    /^[0-9a-zA-Z]([-_\.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_\.]?[0-9a-zA-Z])*\.[a-zA-Z]{2,3}$/i;
  const pw = userInfo.password;
  let regpw =
    /^(?=.*?[A-Z])(?=.*?[a-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).{8,12}$/;
  const regname = userInfo.name.length >= 2 && userInfo.name.length < 6;

  // 유효성 검사
  const [emailValidation, setemailValidation] = useState(false);
  const [passwordValildation, setPasswordValidation] = useState(false);
  const [pwCheckValidation, setPwCheckValidation] = useState(false);
  const [nameValidation, setNameValidation] = useState(false);
  const [teamValidation, setTeamValidation] = useState(false);
  const [teamPosiValidation, setTeamPosiValidation] = useState(false);

  // 에러메시지
  const [emailMessage, setEmailMessage] = useState('');
  const [pwMessage, setPwMessage] = useState('');
  const [pwCheckMessage, setPwCheckMessage] = useState('');
  const [nameMessage, setNameMessage] = useState('');
  const [teamMessage, setTeamMessage] = useState('');
  const [teamPosiMessage, setTeamPosiMessage] = useState('');
```
- 해서 유효성 검사하는 로직을 수정했다. errors를 useState로(객체) 상태관리를 했고. 각 input의 error message를 key, value 형식으로 지정해놓았다. <br/>
```js
const [errors, setErrors] = useState({});
  // 유효성 검사
  const validate = () => {
    let errors = {};
    const regemail =
      /^[0-9a-zA-Z]([-_\.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_\.]?[0-9a-zA-Z])*\.[a-zA-Z]{2,3}$/i;
    let regpw =
      /^(?=.*[A-Za-z])(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,12}$/;
    const regname = userInfo.name.length >= 2 && userInfo.name.length < 6;
    if (!userInfo.email.trim()) {
      errors.email = '이메일을 입력해주세요.';
    } else if (!regemail.test(userInfo.email)) {
      errors.email = '이메일 형식이 올바르지 않습니다.';
    }
    if (!userInfo.password.trim()) {
      errors.password = '비밀번호를 입력해주세요.';
    } else if (!regpw.test(userInfo.password)) {
      errors.password =
        '비밀번호를 8자리 이상 12자리 이하, 숫자/대문자 또는 소문자/특수문자를 포함하여 입력해주세요.';
    }
    if (userInfo.password !== userInfo.confirmpassword) {
      errors.confirmpassword = '비밀번호가 일치하지 않습니다.';
    }
    if (!userInfo.name.trim()) {
      errors.name = '이름을 입력해주세요.';
    } else if (!regname) {
      errors.name = '이름은 2글자 이상, 6글자 미만으로 입력해주세요. ';
    }
    if (!userInfo.team.trim()) {
      errors.team = '팀명을 입력해주세요.';
    }
    if (!userInfo.teamposition.trim()) {
      errors.teamposition = '직급을 선택해주세요.';
    }
    return errors;
  };
```
- input의 값들을 다 입력하고 나면 errors의 길이를 확인하여 성공여부를 나누었다.
```js
const handleSubmit = e => {
    e.preventDefault();
    const errors = validate();
    if (Object.keys(errors).length === 0) {
      signUpMutate(userInfo);
    } else {
      setErrors(errors);
    }
  };
```
- 또한 기존에는 label이 아닌 div를 사용해 소제목을 눌러도 아무 반응이 없었지만 현재는 소제목(이메일, 비밀번호, 이름 등...)을 누르면 input창이 focus가 되게 만들었고
- 사용자가 input에 값을 입력하고 잘못해 새로고침을 눌렀을 때 값을 다시 입력해야하는 부분을 고려해 localStorage에 담아 기억할 수 있도록 했다.
```js
useEffect(() => {
    const savedFormData = JSON.parse(localStorage.getItem('userInfo'));
    if (savedFormData) {
      setUserInfo(savedFormData);
    }
  }, []);

  useEffect(() => {
    localStorage.setItem('userInfo', JSON.stringify(userInfo));
  }, [userInfo]);
```
- 하지만 이렇게 하니 회원가입을 한 이후에 다시 회원가입 페이지로 넘어가면 기존의 정보들이 담겨져 input란에 그대로 값이 적혀있고, localStorage에서 모든 정보들을 볼 수 있는 이슈가 생겼다.
- 해서 새로고침을 누를경우 사용자에게 한번 더 확인하는 로직을 만들었다.
```js
const preventClose = e => {
    e.preventDefault();
    e.returnValue = '';
  };

  useEffect(() => {
    (() => {
      window.addEventListener('beforeunload', preventClose);
    })();

    return () => {
      window.removeEventListener('beforeunload', preventClose);
    };
  }, []);
``` 



