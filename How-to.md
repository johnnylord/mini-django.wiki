# 如何寫出自己的Middleware
Middleware是用對來對於Request/Response做處理的，使用者可以透過繼承Middleware的Interface--MiddlewareMixin來時做出屬於自己的Middleware
```python=
class MiddlewareMixin:
    def __init__(self, get_response=None):
        self.get_response = get_response
        super().__init__()

    def __call__(self, request):
        response = None
        if hasattr(self, 'process_request'):
            response = self.process_request(request)
        if response is None:
            response = self.get_response(request)
        if hasattr(self, 'process_response'):
            response = self.process_response(request, response)
        return response
```
######
 **get_response()** 是一個可以呼叫的Object，有可能是下一層的Middleware或是處理views和url的function，使用者可以不用清楚的知道他實際是什麼

## __init__(get_response)
Middleware在建立時，一定需要接受一個get_response的object。
## process_request(request)
 **request** 是一個WSGIRequest物件
 **process_request(request)** 是用來對request進行預處理的method，使用者可以透過定義 **process_request(request)** 來對request進行處理
## process_response(request, response)
 **request** 是一個WSGIRequest物件， **response** 是一個WSGIResponse物件
 **process_response(request, response)** 是對於response進行處理的method，在將response傳回顧客前，使用者可以透過定義 **process_response** 對response進行處理
## process_exception(request, exception)
 **request** 是一個WSGIRequest物件， **exception** 是一個由server內部arise的一個exception
 **process_exception** 當程式內部出現錯誤而產生exception時，可以透過定義process_exception來決定要如何處理exception

# 要怎麼啟用自己定義的Middleware
需要將使用者自己定義的Middleware，加到在settings.py中MIDDLEWARE的list中，
<br>
```python=
MIDDLEWARE = [
    'middleware.security.SecurityMiddleware',
    'middleware.errorhandle.ErrorHandle',
]
```
<br>
在這個list中，每一個component都是一個用來表示Middleware object路徑的字串，當執行

 ** python manage.py runserver **

時，便會將這個list的所有component載入並且串接在一起。

