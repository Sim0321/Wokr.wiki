## 리펙토링 전
### react-query는 비동기로 데이터를 가져와 undefined 현상
![image](https://user-images.githubusercontent.com/105590167/232319847-4192743b-bc9f-4603-b60d-bd658e3d3fa7.png)
```js
const TodoNavi = ({ todayFormat, getAllTodo }) => {
  const haveDay = getAllTodo?.map(todo => {
    return todo.targetDate;
  });

  const today = new Date();

  let date = new Date(today.getFullYear(), today.getMonth(), today.getDate());

  let makeWeek = date => {
    let day = date.getDay();
    let week = [];

    for (let i = 0; i < 7; i++) {
      let newDate = new Date(date.valueOf() + 86400000 * (i - day));
      let dateValue;
      if (i === 0) {
        dateValue = '일';
      } else if (i === 1) {
        dateValue = '월';
      } else if (i === 2) {
        dateValue = '화';
      } else if (i === 3) {
        dateValue = '수';
      } else if (i === 4) {
        dateValue = '목';
      } else if (i === 5) {
        dateValue = '금';
      } else if (i === 6) {
        dateValue = '토';
      }

      let format = '';
      if (newDate.getMonth() + 1 < 10 && newDate.getDate() < 10) {
        format = `0${newDate.getMonth() + 1}월 0${newDate.getDate()}일`;
      } else if (newDate.getMonth() + 1 < 10) {
        format = `0${newDate.getMonth() + 1}월 ${newDate.getDate()}일`;
      } else if (newDate.getDate() < 10) {
        format = `${newDate.getMonth() + 1}월 0${newDate.getDate()}일`;
      } else {
        format = `${newDate.getMonth() + 1}월 ${newDate.getDate()}일`;
      }

      week.push({
        dateValue,
        month: `${newDate.getMonth() + 1}`,
        date: `${newDate.getDate()}`,
        year: `${newDate.getFullYear()}`,
        format: format,
        includes: haveDay?.includes(format),
      });
    }
    return week;
  };

  let week = makeWeek(date);

  const [state, setState] = useState({
    date,
    week,
  });

  const onPressArrowLeft = () => {
    let newDate = new Date(state.date.valueOf() - 86400000 * (7 * 1));
    let newWeek = makeWeek(newDate);
    setState({
      ...state,
      date: newDate,
      week: newWeek,
    });
    console.log('newWeek :', newWeek);
  };

  const onPressArrowRight = () => {
    let newDate = new Date(state.date.valueOf() + 86400000 * (7 * 1));
    let newWeek = makeWeek(newDate);
    setState({
      ...state,
      date: newDate,
      week: newWeek,
    });
  };
```
- react-query를 이용해 부모 컴포넌트로부터 데이터를 props로 값을 받아오고, 주간 달력을 만드는 과정에서 7개의 날짜들이 데이터에 포함이 되어있는지 없는지를 판단해야하는 상황이였다. 
- 하지만 react-qeury가 비동기적으로 데이터를 가져오기 때문에 includes라는 key의 value가 undefined로 출력이 된다. 
- 이 이슈를 해결하기 위해서 useEffect와  react-query의 isLoading옵션이 있지만 isLoading을 이용하기로 결정.
### 해결영상
![WOKR-Chrome-2023-04-16-23-49-05](https://user-images.githubusercontent.com/105590167/232321162-0776b5eb-3812-40f9-82af-fa032759a942.gif)

### 깜빡임 이슈
- 이렇게 데이터가 적을 경우엔 깜빡이는 것 같은 현상이 생긴다. UX적으로 별로라고 판단해 다른 방법으로 이슈 해결
```js
const { data: getAllTodo, isLoading } = useQuery(['ALLTODO'], GetAllTodo, {
    onSuccess: response => {},
    onError: response => {},
  });

  const [showLoading, setShowLoading] = useState(true);

  useEffect(() => {
    let timeout;

    if (!isLoading) {
      timeout = setTimeout(() => {
        setShowLoading(false);
      }, 1000);
    }

    return () => {
      clearTimeout(timeout);
    };
  }, [isLoading]);
```
- setTimeout을 이용해 해결, 지금이야 데이터가 적으니 지정시간을 몇초로 걸어놔도 상관없지만 나중에 데이터가 많아지면 최소한의 로딩시간을 어떻게 구하는지 의문이 들어서 검색해 본 결과 유저 피드백과 개발자 도구의 네트워크 탭을 이용해 최소한의 로딩시간을 구한다고 한다.
- 또한 시간에 따라 스피너, 프로그레스바 등으로 보여준다고 한다.
---
### 최종결과(리펙토링 전)
![WOKR-Chrome-2023-04-17-05-55-07](https://user-images.githubusercontent.com/105590167/232341744-0afd7837-69d1-498d-ab5b-d6a4064e3022.gif)

---
# 리펙토링 후
### UX/UI 사용자 피드백
- 많은 사용자의 피드백을 받아본 결과, ToDoPage의 UX/UI가 좋지 않다는 피드백을 많이 받아 수정.





[참고](https://eunjinii.tistory.com/44)


