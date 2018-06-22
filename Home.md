mini-django Wiki
===
mini-django 是現行 Python 網頁框架 Django 的迷你版。**此專案的目的是為了能夠幫助剛進入 Django 的開發者，快速地並可靠地了解 Django 基本的運作**。雖然 Django 官方文件已有詳細的文件做解說和教學如何使用 Django，但是許多新手開發者並不知道 Django 網頁框架中的各個主要部件使怎麼連結相關的，以致於無法好好利用 Django 提供各個方便的功能，以及利用他的擴充性質。

# mini-django 架構圖
![](https://github.com/johnnylord/mini-django/raw/master/images/project.png)
> 此架構圖並非 Django 網頁的架構圖，Django 中還有提供其他的功能處理網路 Request，但是 mini-django 也實做出了最基本的功能。
> Request 處理流程:
> 1. WSGI server 將 request 傳給 mini-django
> 2. request 經過一系列的 Middleware 做前處理/加工
> 3. 透過 request 中的 url 資訊，UrlRouter 將其送往適當的處理地點（views)
> 4. views 會和 database 做溝通，存取資料，並將想要呈現給 Client 的資訊送入 Template engine 中做渲染，產生出 Html 內容。
> 5. 根據 request 處理的路徑，views 所產生的 response 反向沿著路徑返回

# Middleware
Middleware 的主要功能就是對網路 Request 做前處理/加工。其作用可能有關網站安全性，重新導向，新增屬性等功能，透過一系列的 Middleware，可以屏蔽惡意的訊息，違法的來源位址，抑或是維護使用者 Session 的功能。  
![Middleware](https://github.com/johnnylord/mini-django/blob/master/images/middleware.png?raw=true)

# UrlRouter
UrlRouter 的主要功能便是將 request 導向正確的處理地點(views)。request 中的 path_info 儲存著 url 的相關資訊，UrlRouter則會從中取出有用的資訊（例如：取出參數值)，並將這些 request 和這些資訊連帶送到 url 相關到的 view 函式。  
![UrlRouter](https://github.com/johnnylord/mini-django/blob/master/images/urlrouter2.png?raw=true)

# Template Engine
Template Engine 的主要功能就是可以將開發者之前定義好的 html 模板，透過 mini-django 傳入的資訊（context)，渲染出一個完整的 html 檔案內容。  
![Template Engine](https://github.com/johnnylord/mini-django/blob/master/images/template%20engine.png?raw=true)

# Database
Django 使用 ORM 技術，讓使用者透過定義類別，將此類別對應到 Database 中的某一個 Table，並直接透過該類別操作 Database，不用輸入其他操作 Database 的語言語法(SQL)。
但是 mini-django 包裝 Database 的方式比較粗糙，我們統一定義一個操作 Database 的物件，並只能透過該物件操作 Database。  
![Database](https://github.com/johnnylord/mini-django/blob/master/images/database.png?raw=true)

# views
view 說白只是 Python 中的一個函式，它註冊在一個或多個 url 位址上，當 reqeust 近來之時，UrlRouter 便是將 request 送往註冊在此 url 上的 view 做處理。  
![View](https://github.com/johnnylord/mini-django/blob/master/images/views.png?raw=true)