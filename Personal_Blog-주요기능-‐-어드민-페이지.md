## 📌설명

Django 에서 기본적으로 제공하는 기능중 하나인 어드민 페이지를 사용하였습니다. <br/>
<br/>

settings.py 의 Installed_Apps=[] 에 블로그의 필요한 다양한 기능을 추가하였습니다. <br/>
<br/>

이를통해 유저관리, 구글 로그인, 유저 권한 설정등 강력한 기능을 간편하게 이용할수 <br/>있었습니다. <br/>

### 🎨이미지
<details>
<summary>최종 어드민 페이지</summary>

![Admin_Page](https://github.com/MinjoonHK/Management_system/assets/108560916/befe3bad-9a59-49e6-ac9f-074bb3155145)
</details>


### 👤슈퍼유저 생성
#### 1. 장고 터미널에 아래와 같은 명령어를 입력합니다.

```
python manage.py createsuperuser UserName
```

#### 2. 만약 비밀번호를 잊어버렸다면 아래와 같은 명령어를 입력합니다.

```
python manage.py changepassword UserName
```


### 💻Code
<details>
<summary>settings.py</summary>

```python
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
```
</details>