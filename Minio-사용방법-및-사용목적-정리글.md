# Minio란?

- 로컬 환경에서 구축 가능한 오브젝트 스토리지 서버
- aws s3와의 호환되는 클라우드 스토리지를 구축할 수 있는 도구


# Minio를 사용하는 이유
![20240825_212043](https://github.com/user-attachments/assets/087537a7-82c9-4f40-b306-3833d494d273)

* Amazon S3클라우드 스토리지 서비스와 완벽하게 호환되기 때문에, Amazon S3의 SDK를 사용할 수 있기 때문 
![20240825_212203](https://github.com/user-attachments/assets/e0f8d4d1-5021-4ad2-a189-904d009b4129)

    * 즉 같은 라이브러리로 설정만 바꾼 Bean을 등록해서 사용 가능


* AWS S3를 직접 테스트하기 위해서는 실제 AWS S3 버킷이 필요하며, 프리티어 사용량 낭비가 됨
![20240825_005945](https://github.com/user-attachments/assets/986e8884-37b8-4dee-9d66-88c504580111)
    * Minio는 로컬에서 s3와 같은 역할을 하기 때문에, 이 문제를 해결할 수 있음

# Minio 설치 링크
* Window: https://min.io/docs/minio/windows/index.html
* Docker: https://min.io/docs/minio/container/index.html
    * 설치 참고: https://codenoyes.tistory.com/72



# Minio 설정 방법

* 설치 링크를 참고하여, minio를 설치 후, 버킷과 key를 생성
![20240825_005508](https://github.com/user-attachments/assets/cf989016-2f5b-493e-b974-1486d855e299)

* 생성된 버킷명, region, key, minio 서버 url을 설정 파일에 추가.
![20240825_005945](https://github.com/user-attachments/assets/86c26f14-46fa-4194-bdbb-e2abad72bd20)

* 설정이 잘 되면 spring boot 서버를 실행시켰을 때, 에러 없이 잘 실행됨


# Minio를 활용한 테스트
![20240825_213449](https://github.com/user-attachments/assets/9e006847-a2f4-4d52-ac4e-8bb47cf76bdb)
* ImageService의 업로드,수정, 삭제 기능을 이용하여 테스트한 결과, 모두 잘 적용되는 것을 확인할 수 있음
(삭제는 swagger-ui로 진행)

# S3를 쓰고 싶다면?
![20240825_005231](https://github.com/user-attachments/assets/3ea39ae1-cfc9-4c87-a146-421e8815d940)

* AWS에서 개인 S3 버킷 생성 및 IAM 권한 설정 추가해서, 
등록된 amazonS3 bean 사용하면 됨
![20240825_005300](https://github.com/user-attachments/assets/7e8abaf8-f48b-47f3-99c4-fc805208bb17)
* 주석된 코드를 바꿔주기만 하면 바로 기능 사용 가능!
