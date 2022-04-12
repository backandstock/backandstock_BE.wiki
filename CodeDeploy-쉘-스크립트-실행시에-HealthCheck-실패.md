# 문제상황 
![image](https://user-images.githubusercontent.com/93500189/162960523-7b7e1260-48b9-421a-a8ad-a6988244f1da.png)
docker-compose를 사용하여 springboot와 redis 서버를 up하는 상황에서 빌드가 완료되었고 실행된 뒤에도 HealthCheck가 안되는 상황 발생

# 해결방안 
1. springboot, redis 서버 구동에 문제가 있는지 파악
2. springboot 서버가 구동 되자마자 꺼져버리는 에러가 있음을 확인
3. Github Repository에는 보안문제로 properties 설정파일이 gitignore 설정 되어있어, 해당 파일이 빠진상태로 build가 되어 발생한 문제

# 의견 조율
properties 파일은 repository에 업로드 할수 없으므로 EC2 서버 자체에 properties 설정파일을 업로드하면 정상 빌드가 가능하다고 판단

# 의견 결정 
Git bash 등의 터미널이나 FileZila 등의 Utility를 사용하여 EC2 서버에 properties 설정파일 업로드

# 코드
![image](https://user-images.githubusercontent.com/93500189/162961648-ac9cfd32-2a74-4516-83a4-cbbdcd3796c3.png)

쉘 스크립트 정상구동 확인완료

![image](https://user-images.githubusercontent.com/93500189/162961711-6cb61e89-4039-4629-a545-b48bec5c03f5.png)

