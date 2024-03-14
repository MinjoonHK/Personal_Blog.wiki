## 📌설명

검색은 검색창에 tag 를 입력하면 해당 tag 에 맞는 포스트들을 불러오도록 <br/>구현하였습니다. <br/>
<br/>
검색 위젯은 searchWidget.html 에 bootstrap4 을 이용하여 구현하였습니다. <br/>

### 🎨이미지
<details>
<summary>검색 위젯</summary>

![검색](https://github.com/MinjoonHK/Management_system/assets/108560916/1eeb1a1d-e173-4c2e-b22b-7dbcea54441e)
</details>

#### 💻Code
<details>
<summary>views.py</summary>

```python
class PostSearch(PostList):
    paginated_by = None

    def get_queryset(self):
        q = self.kwargs['q']
        post_list = Post.objects.filter(
            Q(title__contains=q) | Q(tags__name__contains=q)
        ).distinct()
        return post_list

    def get_context_data(self, **kwargs):
        context = super(PostSearch, self).get_context_data()
        q = self.kwargs['q']
        context['search_info'] = f'search: {q} ({self.get_queryset().count()})'
        return context
```
</details>

<details>
<summary>searchWidget.html</summary>

```html
 <div class="col-lg-4">
                    <!-- Search widget-->
                    <div class="card mb-4">
                        <div class="card-header">Search by Tags</div>
                        <div class="card-body">
                            <div class="input-group">
                                <input class="form-control" type="text" placeholder="Enter search term..." id="search-input" aria-label="Enter search term..." aria-describedby="button-search" />
                                <button class="btn btn-primary" id="button-search" type="button" onclick="searchPost();">Go!</button>
                            </div>
                            {% if search_info %}<small class="text-muted">{{ search_info }}</small>{% endif %}
                        </div>
                    </div>
                    <!-- Categories widget-->
                    <div class="card mb-4">
                        <div class="card-header">Tag List</div>
                        <div class="card-body">
                            <div class="row">
                                <div class="col-sm-6">
                                    <ul class="list-unstyled mb-0">
                                        <li>Python</li>
                                        <li>C++</li>
                                        <li>Web-Application</li>
                                    </ul>
                                </div>
                                <div class="col-sm-6">
                                    <ul class="list-unstyled mb-0">
                                        <li>Computer Vision</li>
                                        <li>Pytorch</li>
                                        <li>Arduino</li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </div>
```
</details>