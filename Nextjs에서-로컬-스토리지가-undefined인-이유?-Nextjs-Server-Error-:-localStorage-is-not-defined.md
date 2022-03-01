## 발생 원인
클라이언트 사이드 어플리케이션으로 작업하는 데 익숙하다면 `localStorage`를 서버에서 액세스할 수 없다는 사실이 놀라울 수 있습니다.

`window` 객체에 `localStorage`가 정의되어 있지 않고 Next.js가 클라이언트 사이드 렌더링 전에 서버 사이드 렌더링을 수행하기 때문입니다.

따라서 페이지가 클라이언트에서 로드되고 `window` 객체가 정의될 때까지 `localStorage`에 액세스할 수 없습니다.


![image](https://user-images.githubusercontent.com/59217352/156160884-3c35a010-7b28-4a57-bdaf-50ee0cc91652.png)

# 해결

컴포넌트 내부에 부수 효과를 처리하는 useEffect에서 localStorage에 액세스하는 방식으로 해결합니다.

![image](https://user-images.githubusercontent.com/59217352/156160968-b6a19a1b-790c-4187-93e6-2526459c9b80.png)

![image](https://user-images.githubusercontent.com/59217352/156160935-2bf8e2ac-5704-49ee-9710-f6c536922e08.png)