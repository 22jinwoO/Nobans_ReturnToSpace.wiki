# 📌 GPGS 연동

  ###  ✔️ GPGS 연동 및 플레이팹 서버 자동 회원가입 및 로그인
  - GPGS 연동으로 구글플레이 로그인
  - 구글플레이 로그인 성공 시 GooglePlayFabLogin() 콜백함수 호출
  - 구글 로그인 성공 시 자동으로 플레이팹 로그인
  - 플레이팹 로그인 실패시 GooglePlayFabRegister() 콜백함수 호출
  - 구글ID로 플레이팹 서버 자동 회원가입 후 회원가입 성공 시 GooglePlayFabLogin() 콜백함수 호출하여 다시 플레이팹 서버 로그인

---

  ###  💻 code
<details>
<summary>PlayFabManager.cs - 구글 로그인 </summary>

```C#
void Init() //구글플레이 로그인 하기전 호출되는 함수
    {
        var config = new PlayGamesClientConfiguration.Builder().EnableSavedGames().Build();
        PlayGamesPlatform.InitializeInstance(config);
        PlayGamesPlatform.DebugLogEnabled = true;
        PlayGamesPlatform.Activate();
    }

public IEnumerator GoogleLogin()    // 구글 로그인 버튼 클릭 시 호출되는 함수
    {
        Init();
        yield return null;
        Social.localUser.Authenticate((success) =>
        {
            if (success)
            {
                StartManager.instance.googleloginTxtBtn.interactable = false;
                StartManager.instance.loginTxtBtn.interactable = false;
                StartManager.instance.registerTxtBtn.interactable = false;
                GooglePlayFabLogin();
            }
            else
            {
                StartManager.instance.googleloginTxtBtn.interactable = true;
                StartManager.instance.loginTxtBtn.interactable = true;
                StartManager.instance.registerTxtBtn.interactable = true;
                StartManager.instance.popUpObj.SetActive(true);

                StartManager.instance.popUptxt.text = "로그인에 실패하셨습니다.";
            };
        });
    }

public void GoogleLogout()  //구글 로그아웃 시 호출하는 함수
    {
        isGoogleLogin = false;
        ((PlayGamesPlatform)Social.Active).SignOut();
    }
```
</details>

<details>
<summary>PlayFabManager.cs - 구글 로그인 성공 OR 실패 시 콜백함수 호출 </summary>

```C#
public void GooglePlayFabLogin()    //구글 로그인 성공 시 플레이팹 자동으로 로그인하도록 설정, 실패시 GooglePlayFabRegister 콜백함수 호출
    {
        string userId = Social.localUser.id.Replace("_", "").Substring(0, 5);
        var request = new LoginWithEmailAddressRequest { Email = userId + "@rand.com", Password = userId + "#$%" };
        PlayFabClientAPI.LoginWithEmailAddress(request, (result) => OnLoginSuccess(result), (error) => GooglePlayFabRegister());
        isGoogleLogin = true;
    }

    public void GooglePlayFabRegister() // 구글플레이 로그인 성공했을 때 플레이팹 서버에서 회원가입이 안되어있을 경우 자동으로 회원가입하도록 설정
    {
        string userId = Social.localUser.id.Replace("_", "").Substring(0, 5);
        var request = new RegisterPlayFabUserRequest { Email = userId + "@rand.com", Password = userId + "#$%", Username = userId, DisplayName = Social.localUser.userName };
        PlayFabClientAPI.RegisterPlayFabUser(request, (result) => { GooglePlayFabLogin(); },
            (error) => {
                StartManager.instance.googleloginTxtBtn.interactable = true;
                StartManager.instance.loginTxtBtn.interactable = true;
                StartManager.instance.registerTxtBtn.interactable = true;
                StartManager.instance.popUpObj.SetActive(true);
                StartManager.instance.popUptxt.text = $"회원가입에 실패하셨습니다.";
            });
    }
```
</details>


---


  ###  📷 View

<details>

<summary>구글 계정 로그인 시도</summary>

![이미지](https://github.com/22jinwoO/Nobans_ReturnToSpace/blob/main/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7/%EA%B5%AC%EA%B8%80%20%EA%B3%84%EC%A0%95%20%EB%A1%9C%EA%B7%B8%EC%9D%B8%20%EC%8B%9C%EB%8F%84.jpg)

</details>


<details>

<summary>구글 계정 로그인 성공</summary>

![이미지](https://github.com/22jinwoO/Nobans_ReturnToSpace/blob/main/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7/%EA%B5%AC%EA%B8%80%20%EA%B3%84%EC%A0%95%20%EB%A1%9C%EA%B7%B8%EC%9D%B8%20%EC%84%B1%EA%B3%B5.jpg)

</details>

<details>

<summary>구글 계정 로그인 후 타이틀 화면</summary>

![이미지](https://github.com/22jinwoO/Nobans_ReturnToSpace/blob/main/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7/%EA%B5%AC%EA%B8%80%20%EA%B3%84%EC%A0%95%20%EB%A1%9C%EA%B7%B8%EC%9D%B8%20%EC%8B%9C%20%ED%83%80%EC%9D%B4%ED%8B%80%20%ED%99%94%EB%A9%B4.jpg)

</details>