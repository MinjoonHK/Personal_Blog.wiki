## 📌설명

댓글기능은 블로그의 상세페이지에 들어갔을때 만약 유저가 로그인 되어있다면 <br/>
댓글을 작성할수 있고 그렇지 않다면 열람만 가능하도록 구현하였습니다.<br/>
<br/>
댓글은 comments.html 파일에 작성하였고 if 구문을 통하여 유저의 로그인 여부를 <br/>확인하였습니다. <br/>
<br/>
댓글 작성기능은 views.py 의 new_comment 에 정의하였습니다. </br>
<br/>

만약 해당 포스트에 댓글이 존재한다면 models.py 의 정의된 comment 클래스를 통해 <br/>해당 포스트에 있는
댓글을 모두 화면에 출력합니다. <br/>


#### 🎨이미지
<details>
<summary>로그인 전</summary>

![댓글2](https://github.com/MinjoonHK/Management_system/assets/108560916/410ff5e6-0b2c-4bb9-993c-e65bca80c226)
</details>

<details>
<summary>로그인 후</summary>

![댓글](https://github.com/MinjoonHK/Management_system/assets/108560916/b4949dd9-29b9-4ae3-8a01-a4d7cb6be94b)
</details>

#### 💻Code
<details>
<summary>commentBox.html</summary>

```html
<div class="comment-area">
                <!-- Comments Form -->
                <div class="card my-4">
                    <h5 class="card-header">Leave a Comment</h5>
                    <div class="card-body">
                        {% if user.is_authenticated %}
                        <form id="comment-form" method="POST" action="{{ post.get_absolute_url }}new_comment/">
                            {% csrf_token %}
                            <div class="form-group">
                                {{ comment_form | crispy }}
                            </div>
                            <hr/>
                            <button type="submit" class="btn btn-primary">Submit</button>
                        </form>
                        {% else %}
                        <div style="text-align:center">
                            <a role="button" class="btn btn-outline-dark btn-block btn-lg" href="#" data-toggle="modal" data-target="#lgoinModal">Log in and Leave a comment</a>
                            </div>
                        {% endif %}
                    </div>
                </div>
                {% if post.comment_set.exists %}
                    {% for comment in post.comment_set.iterator %}
                    <!-- Single Comment -->
                    <div class="media mb-4" id="comment-{{ comment.pk }}">
                        <img class="d-flex mr-3 rounded-circle" src="http://placehold.it/50x50" alt="">
                        <div class="media-body">
                            <h5 class="mt-0">{{ comment.author.username }} &nbsp;&nbsp; <small class="text-muted">{{ comment.created_at }}</small>
                            </h5>
                            <p>{{ comment.content | linebreaks }}</p>
                        </div>
                    </div>
                    {% endfor %}
                {% endif %}
            </div>
```
</details>

<details>
<summary>views.py</summary>

```python
def new_comment(request, pk):
    if request.user.is_authenticated:
        post = get_object_or_404(Post, pk=pk)

        if request.method == 'POST':
            comment_form = CommentForm(request.POST)
            if comment_form.is_valid():
                comment = comment_form.save(commit=False)
                comment.post = post
                comment.author = request.user
                comment.save()
                return redirect(post.get_absolute_url())
        else:
            return redirect(post.get_absolute_url())
    else:
        raise PermissionDenied
```
</details>

<details>
<summary>models.py</summary>

```python
class comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    author = models.ForeignKey(User, null=True, on_delete=models.CASCADE)
    content = models.TextField(null=True, blank=True, default='')
    created_at = models.DateTimeField(auto_now_add=True)
    modified_at = models.DateTimeField(auto_now=True)

    def __str__(self):
        return f'{self.author}::{self.content}'
```
</details>