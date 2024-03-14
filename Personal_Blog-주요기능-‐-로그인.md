## 📌설명

로그인은 장고에서 제공하는 django.contrib.auth 를 이용해서 구현하였습니다. <br/>
<br/>

로그인 관련 설정은 settings.py 에 해두었고 로그인 성공시 메인페이지로 리다이렉트 <br/>되게 구현하였습니다. <br/>
<br/>

로그인 모달은 loginModal.html 에 구현하였습니다. <br/>
<br/>

또한 장고에서 제공하는 기능인 어드민 페이지를 통해 유저 관리를 <br/>간편하게 구현할수 있었습니다. <br/>

### 🎨이미지
<details>
<summary>로그인 모달</summary>

![로그인 창](https://github.com/MinjoonHK/Management_system/assets/108560916/3ecf51fe-87cc-4ef1-9390-5d940abbc6dc)
</details>

<details>
<summary>유저 관리</summary>

![유저관리](https://github.com/MinjoonHK/Management_system/assets/108560916/de644956-ab49-4297-b754-2734314546f3)
</details>

### 💻Code
<details>
<summary>loginModal.html</summary>

```html
<div class="modal fade" id="loginModal" tabindex="-1" aria-labelledby="logInModalLabel" aria-hidden="true">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header">
        <h1 class="modal-title fs-5" id="loginModalLabel"><i class="fa-solid fa-right-to-bracket"></i>&nbsp Log In</h1>
        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
      </div>
      <div class="modal-body">
        <div class="row">
           <div class="d-grid gap-2 col-6 mx-auto">
                <a role="button" class="btn btn-outline-dark w-100 btn-sm" href ="{% provider_login_url 'google' %}"><i class="fa-brands fa-google"></i>&nbsp&nbsp Log in with Google</a>
                <a role="button" class="btn btn-outline-dark w-100 btn-sm" href ="/accounts/login/"><i class="fa-regular fa-envelope"></i>&nbsp&nbsp Log in with Email</abutton>
            </div>
            <div class="d-grid gap-2 col-6 mx-auto">
                <a role="button" class="btn btn-outline-dark w-100 btn-sm" href ="/accounts/signup/"><i class="fa-regular fa-user"></i>&nbsp&nbsp Sign Up with Email</a>
            </div>
        </div>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
        <button type="button" class="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>
```
</details>

<details>
<summary>settings.py</summary>

```python
LOGIN_REDIRECT_URL = '/blog'
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.sites',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'blog',
    'single_pages',
    'allauth',
    'allauth.account',
    'allauth.socialaccount',
    'allauth.socialaccount.providers.google',
    'crispy_forms',
]
AUTHENTICATION_BACKENDS = (

    'django.contrib.auth.backends.ModelBackend',
    'allauth.account.auth_backends.AuthenticationBackend',
)
</details>