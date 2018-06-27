# 先前準備
首先先clone Mini-Django，並且進入 **mini-django/** 資料夾
```
git clone https://github.com/johnnylord/mini-django
cd mini-django/
```

# 創立專案
```
python3 manage.py startproject
```
透過這個指令可以在當前目錄下創立一個名為 **project/** 的mini-django專案，裡面主要有一個 **settings.py** 和 **urls.py**
* settings.py
    * 包含著目前此專案的設定
# 創立application
```
python3 manage.py startapp
```
透過這個指令創建名為 **home** 的application,application可以讓讓使用者自己定義需要對request做甚麼相對應的動作，例如跟資料庫做溝通，回傳html file
* views.py
    * 使用者定義處理request並且回傳response的地方

這個時候你的 **mini-django/** 資料夾下，會多出兩個資料夾
```
project/
    __init__.py
    settings.py
    urls.py
home/
    __init__.py
    urls.py
    views.py
```

## 調整設定
因為新增了application所以需要在 **project/settings.py** 的 **INSTALLED_APP** 之中新增application的名稱
### project/settings.py
```
INSTALLED_APP = [
    'contrib.staticfiles',
    'home',
]
```
# Write the first views
在預設application的 **views.py** 中我們已經先幫你宣告了index的function，可以自己決定要return甚麼樣的Response，這邊提供了最簡單的範例
### home/views.py
```
def index(request):
    return render(request, "index.html", {'name':'mini-django','number':['welcome','to','mini-django']})
```

# Write the first urls
現在已經寫好了 **views.py** ，需要在 **urls.py** 中定義URLconf將request map到相對應的function，在預設中，我們已經在 **home/urls.py** 中先寫好了index的URLconf，此時只剩下在 **project/urls.py** 中新增可以導向 **home/urls.py** 的URLconf，這邊提供了最簡單的範例
### project/urls.py
```
urlpatterns = [
    url(r'^home/',include('home.urls')),
]
```
# Write template
在template的尋找上，我們會優先尋找application下名為 **template** 的資料夾，所以你需要再application中新增 **template/** 的資料夾，並且在裡面可以撰寫自己的template，在這邊提供了最簡單的範例
### home/template/index.html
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
在Mini-Django的template中，可以利用 **{%%}** ， **{{}}** 的方式將特殊的python語法透過template engine的compile將之嵌入到html file當中，

# Write Static file
```
<link rel='stylesheet' type='text/css' href="{% static 'style.css' %}">
```
當template engine在編譯template file的時候，會將 **{% static 'style.css' %}** 編譯成實際的路徑，而編譯成的路徑便會優先尋找 **home/static/** 資料夾下的static file，因此使用者需要先在 **home/** 資料夾中新增 **static/** 的資料夾，並在內部創立 **style.css**，或是 **test.js** (剛剛在index.html中所引用)

# Runserver
以上設定都完成之後便可以回到 **mini-django/** 並將mini-django run起來看看囉！
```
python3 manage.py runserver
```
趕快去 **http://127.0.0.1:8000/home/index/** 檢查看看吧！
