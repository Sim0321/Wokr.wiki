## CloudFront로 배포 404 Error
- 로컬환경에서는 에러 없이 잘 작동하고 그랬지만 S3 버킷에 저장 후 CloudFront를 이용해 배포를 하니 콘솔창에 404 Error가 뜨는 상황
---
### 원인
- s3에 SPA(single page Aplication)을 이용해 구성하면 Redirect가 발생해 403/404 같은 Access Denied가 발생.
---
### 해결
- 배포 > 오류페이지 > 사용자 정의 오류 응답 생성 > 응답 페이지 경로(/index.html) 설정 > http 응답 코드(200:확인)
![image](https://user-images.githubusercontent.com/105590167/232348251-d33cfd57-696d-4e9d-8dfd-bc54a9ceb8b1.png)

## CloudFront 캐싱
- 분명 s3 버킷에 build된 파일들을 잘 업로드 했는데도 불구하고 적용이 안되는 상황 발생
- 즉, 캐시된 파일의 TTL(Time To Live, 패킷의 생존 시간)이 아직 남아 있는데, Origin 파일이 변경이 되는 상황
---
### 원인
- CloudFront는 AWS에서 제공하는 CDN(Content Delivery Network)로, 각 엣지에 Origin 파일을 캐시해서 갖고 있다.
- 엣지에서 캐시된 파일은 TTL이 있어 TTL이 만료되기 전까지 특별한 요청이 없으면 Origin 파일을 요청하지 않음
--- 
### 해결
- 무효화 탭을 통해 Object Paths에 전체 경로(/*) 무효화 선언

