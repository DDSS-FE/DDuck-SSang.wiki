# 1️⃣ 어쩌다 버그를 마주했는가

- Window 환경에서 nodemon library를 사용한 백엔드 서버를 실행시켰을 때 다음과 같은 에러 메시지가 출력됨 ![](https://www.notion.so/Nodemon-Powershell-da7d70fbedaa44f8b4ff5be414e56259#5d4384aeba43464088e2b5c2131a029c)

# 2️⃣ 원인은 무엇인가

- ‘||’ 토큰을 powershell에선 제대로된 명령어로 인식하지 못하면서 발생하는 문제로 보임


# 3️⃣ 어떤 시도를 해보았나

- 다른 팀원들에게 발생하지 않았던 문제라 repo를 클론 받아 재설치 하고, nodemon 라이브러리를 재설치하는 등 환경을 다르게 해서 실행시켜보았지만 여전히 같은 오류가 발생하여 비슷한 사례를 구글링하여 해결


# 4️⃣ 최종 해결방법

- script shell에 powerhsell 관련 config를 세팅하고 nodemon을 재설치 하는 방법으로 해결

```powershell
npm config set script-shell cmd

npm i nodemon

npm config set script-shell powershell
```