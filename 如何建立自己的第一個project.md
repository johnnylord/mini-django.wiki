# 創立專案
```
python manage.py startproject
```
透過這個指令可以在當前目錄下創立一個mini-django的專案，裡面主要有一個 ***settings.py*** 和 ***urls.py***
* settings.py
    * 包含著目前此專案的設定
# 創立application
```
python manage.py startapp
```
透過這個指令創建application,application可以讓讓使用者自己定義需要對request做甚麼相對應的動作，例如跟資料庫做溝通，回傳html file
* views.py
    * 使用者定義處理request並且回傳response的地方

## 調整設定
因為新增了application所以需要在 ***project/settings.py***的INSTALLED_APP之中新增application的名稱
### project/settings.py
```
INSTALLED_APP = [
    '<application_name>'
]
```
# Write the first views
在預設application的views.py中我們已經先幫你宣告了index的function，可以自己決定要return甚麼樣的Response，這邊提供了最簡單的範例
### app/views.py
```
def index(request):
    return render(request, "index.html", {'name':'mini-django','number':['welcome','to','mini-django']})
```

# Write the first urls
現在已經寫好了views.py，需要在urls.py中定義URLconf將request map到相對應的function，在預設中，我們已經在application/urls.py中先寫好了index的URLconf，此時只剩下在project/urls.py中新增可以導向application/urls.py的URLconf，這邊提供了最簡單的範例
### project/urls.py
```
urlpatterns = [
    url(r'^home/',include('<application_name>.urls')),
]
```
# Write template
在template的尋找上，我們會優先尋找application下名為template的資料夾，所以你需要再application中新增template/的資料夾，並且在裡面可以撰寫自己的template，在這邊提供了最簡單的範例
### application/template/index.html
```
<!DOCTYPE html>
<html>
    <head>
        <title>Mini-Django</title>
        <link rel='stylesheet' type='text/css' href="{% static 'style.css' %}">
        <script type='text/javascript' src="{% static 'test.js' %}"></script>
        <meta charest='UTF-8'>
    </head>
    <body>
        <h1>{{name}}</h1>
        {% for i in number %}
            <h2>{{i}}</h2>
        {% endfor %}
    </body>
</html>
```
在Mini-Django的template中，可以利用{%%}，{{}}的方式將特殊的python語法透過template engine的compile將之嵌入到html file當中，

# Write Static file
```
<link rel='stylesheet' type='text/css' href="{% static 'style.css' %}">
```
當template engine在編譯template file的時候，會將{% static 'style.css' %}編譯成實際的路徑，而編譯成的路徑便會優先尋找application/static/資料夾下的static file，因此使用者需要先在application/資料夾中新增static/的資料夾，並在內部創立 ***style.css***，或是 ***test.js*** (剛剛在index.html中所引用)

# Runserver
以上設定都完成之後便可以將mini-django run起來看看囉！
```
python manage runserver
```
趕快去 ***http://127.0.0.1:8000/home/index/*** 檢查看看吧！
