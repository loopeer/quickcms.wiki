## 快速开发配置文件文档

#### Model对象(必填)
```
'model_class' => 'App\Models\Test',
'model_name' => '测试',
```
#### 列表页面
###### 显示字段(必填)
```
'index_column' => array('id', 'name', 'status'),
```
###### 显示名称(必填)
```
'index_column_name' => array('ID', '名称', '状态', '操作'),
```
###### 多表关联
```
'index_multi_join' => array(
        ['users', 'tests.user_id', '=', 'users.id'],
        ['roles', 'tests.role_id', '=', 'roles.id'],
),
```
###### 多表关联字段
```
'index_multi_column' => array('user_id', 'users.name as user_name', 'tests.name', 'roles.name as role_name'),
```