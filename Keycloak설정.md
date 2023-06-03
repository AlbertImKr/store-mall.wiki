1. Login
```
  AdminId: admin
  AdminPassword: password
```
2. Realm name를 kc-oauth2로 설정하고 create Realm 한다
3. Create Client 
```
  1. kc-oauth2 -> Clients -> Create client
  2. Client ID=keycloak -> Next
  3. Clinet authentication -> On -> Next
  4. Valid redirect URIs -> http://localhost:8080/login/oauth2/code/keycloak -> Save
  5. Web origins -> http://127.0.0.1:8080/*
```
4. Clients -> keycloak
5. Credentials -> Client secret 복사 -> api/src/main/resources/application-oauth2.yml -> keycloak의 client-secret에 붙여 놓는다
6. Realm settings -> Login
```
  - User registration -> On
  - Forget password -> On
  - Remember me -> On
  - Email as username -> On
  - Login with email -> On
```
8. Save
