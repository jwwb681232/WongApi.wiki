此包最大的特点就是支持多表jwt认证，要支持多表认证就必须要多个guard，下面，我们就创建两个guard。
* `Admin` 对于admin表（管理员表）
* `Staff` 对应Staff表（员工表）

我们先来创建管理员的，运行以下命令
```shell
php artisan wong:create Admin
```
会在`app`目录下生成两个文件`Models/Admin.php`、`AuthProvider/EloquentAdminProvider.php`

### Admin.php
```php
<?php
namespace App\Models;

use Jwwb681232\WongApi\Models\WongApi;

class Admin extends WongApi
{
    protected $table = '你的表名';
    protected $primaryKey = '你的表主键';
    public    $timestamps = false;
}
```
### EloquentAdminProvider.php
```php
<?php

namespace App\AuthProvider;

use App\Models\Admin;
use Illuminate\Auth\EloquentUserProvider;
use Illuminate\Contracts\Auth\Authenticatable as UserContract;

class EloquentAdminProvider extends EloquentUserProvider
{
    /**
     * Get a user instance based on the primary key
     * @param mixed $identifier
     *
     * @return mixed
     */
    public function retrieveById($identifier)
    {
        return Admin::find($identifier);
    }

    /**
     * Get a user instance based on a given condition
     * @param array $credentials
     *
     * @return mixed
     */
    public function retrieveByCredentials(array $credentials)
    {
        $model = $this->createModel();
        foreach ($credentials as $key => $value) {
            $model = $model->where($key, $value);
        }

        return $model->first();
    }

    /**
     * Compare the obtained user instance with the given conditions
     * @param UserContract $user
     * @param array        $credentials
     *
     * @return bool
     */
    public function validateCredentials(UserContract $user, array $credentials)
    {
        foreach ($credentials as $key => $value) {
            if ($value != $user->$key) {
                return false;
            }
        }

        return true;
    }
}
```

## 根据创建管理员Admin的方法创建Staff

### 添加此EloquentAdminProvider到app/Providers/AuthServiceProvider.php
```php
use Auth;
public function boot()
{
    $this->registerPolicies();

    Auth::provider('eloquent-admin', function($app, array $config) {
        return new EloquentAdminProvider($app['hash'], $config['model']);
    });
    Auth::provider('eloquent-staff', function($app, array $config) {
        return new EloquentStaffProvider($app['hash'], $config['model']);
    });
}
```
