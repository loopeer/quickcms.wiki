## 用户模块
#### 密码登陆API
```
Route::get('login', '\Loopeer\QuickCms\Http\Controllers\Api\AccountController@loginByPassword');
```
#### 验证码登陆API
```
Route::get('login', '\Loopeer\QuickCms\Http\Controllers\Api\AccountController@loginByCaptcha');
```
#### 注册API
// 支持手机号和邮箱2种注册方式，参数分别为phone和email
// 如果业务中有使用到环信IM功能，可在quickcms中配置account_bind_im为true
```
Route::post('register', '\Loopeer\QuickCms\Http\Controllers\Api\AccountController@register');
```