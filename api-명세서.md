# API
## User
- 회원가입
  - **_POST_** ```api/user/signup```
- 로그인 
  - **_POST_** ```api/user/login```
- 회원정보 조회
  - **_GET_** ```api/user/{user_id}```
- 사용자 가이드
  - **_PATCH_** ```api/user/tutorial```
- 팀원 조회
  - **_GET_** ```api/user/team/member```

## Objective
- 목표 생성
  - **_POST_** ```api/objective```
- 목표 전체 조회
  - **_GET_** ```api/objective```
- 목표 상세 조회
  - **_GET_** ```api/objective/detail/{objective_id}```
- 목표 수정
  - **_PATCH_** ```api/objective/{objective_id}```
- 목표 삭제
  - **_DELETE_** ```api/objective/{objective_id}```

## KeyResult
- 핵심결과 생성
  - **_POST_** ```api/{objective_id}/keyresult````
- 핵심결과 전체 조회
  - **_GET_** ```api/keyresult```
- 핵심결과 상세 조회
  - **_GET_** ```api/keyresult/detail/{keyresult_id}```
- 핵심결과 수정
  - **_PATCH_** ```api/keyresult/{keyresult_id}```
- 핵심결과 삭제
  - **_DELETE_** ```api/keyresult/{keyresult_id}````

## ToDo
- ToDo 생성
  - **_POST_** ```api/{objective_id}/{keyresult_id}/todo```
- ToDo 상세 조회
  - **_GET_** ```api/todo/detail/{todo_id}```
- ToDo 완료 확인
  - **_PATCH_** ```api/todo/check/{todo_id}```
- ToDo 수정
  - **_PATCH_** ```api/todo/{todo_id}```
- ToDo 삭제
  - **_DELETE_** ```api/todo/{todo_id}```

## OKR
- 목표 - 핵심결과 전체 조회
  - **_GET_** ```api/okr```

## ToDo 전체 페이지
- ToDo 할 일 주간 전체 목록 조회
  - **_POST_** ```api/todo/week```
- ToDo 기한 만료 목록 조회
  - **_POST_** ```api/todo/expiration```
- ToDo 진행 목록 조회
  - **_POST_** ```api/todo/progress```
- ToDo 완료 목록 조회
  - **_POST_** ```api/todo/completion```

## ToDo 대시보드 조회
  - **_GET_** ```api/todo```