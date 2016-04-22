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
###### 多表关联表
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
###### 显示字段自定义
```
'index_column_rename' => array(
   // 枚举映射
   'name' => array(
      'type' => 'selector',
      'param' => 'test_selector'
   ),
   // 不同值显示不同样式
   'status' => array(
      'type' => 'normal',
      'param' => array(
         0 => '<span class="label label-default">未启用</span>',
         1 => '<span class="label label-success">已启用</span>',
      )
    ),
    // 模态框
    'id' => array(
       'type' => 'dialog',
       'param' => array(
          // a标签name名称
          'name' => 'test_btn',
          //模态框名称
          'target' => 'test_dialog',
          //模态框标题
          'dialog_title' => 'Modal',
          //模态框路由，结尾的'/'不能省略，url后会传递id值，路由需配置
          'url' => '/admin/test/detail/',
          'width' => '80%'
        )
    ),
    // html样式替换
    'avatar' => array(
       'type' => 'html',
       // 图片样式
       'param' => '<a href="%s" target="_blank"><img style="width:50px;height:50px" src="%s" alt=""></a>',
       // 链接样式
       //'param' => '<a href="%s" target="_blank" title="%s">点击查看</a>',
    ),
),
```
###### 显示字段格式化
```
'index_column_format' => array(
    array('column' => 3, 'type' => 'amount'),
    array('column' => 8, 'type' => 'date', 'format' => 'Y-m-d H:i')
),
```