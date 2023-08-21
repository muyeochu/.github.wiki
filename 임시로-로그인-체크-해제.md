## 1. 상황

- `SurveyPage`는 카카오 로그인이 필수인 페이지라서 로그인하지 않으면 로그인 페이지로 이동하게 되어 있음
- local 환경에서 리팩토링을 하기 위해서 로그인하지 않아도 해당 페이지를 열 수 있도록 코드를 수정해야 함

<br>

## 2. 해결

```typescript
// src/components/personal/index.tsx

// ...

const checkLogin = () => {
    // 임시로 항상 로그인 상태인 것처럼 처리
    return false;

    // 기존 코드 주석 처리
    // if (user.accessToken === "") {
    //   alert("로그인이 필요한 서비스입니다.");
    //   navigate("/login");
    //   window.location.reload();
    //   return true;
    // } else return false;
  };

// ...
```

- 로그인 여부를 확인하는 `checkLogin()` 함수의 기존 코드를 주석 처리하고, return 값을 `false`로 수정 

<br>

## 3. 느낀 점

- 프로젝트 당시 본인의 코드에만 집중하여 팀원들이 작성한 코드에 대한 이해가 부족했다.
- 따라서 해당 코드를 찾는데 생각보다 시간이 조금 걸렸다.
- 리팩토링을 하면서 팀원들의 코드도 공부하여 프로젝트 전반의 이해도를 향상시키는 것이 목표다.

