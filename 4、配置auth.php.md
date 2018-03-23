```php
'defaults' => [
    'guard' => 'admin',
    'passwords' => 'users',
],
'guards' => [
    'admin' => [
        'driver' => 'jwt',
        'provider' => 'admin',
    ],
    //...
],
'providers' => [
    'admin' => [
        'driver' => 'eloquent-admin',
        'model' => App\Models\Admin::class,
    ],
    'staff' => [
        'driver' => 'eloquent-staff',
        'model' => App\Models\Staff::class,
    ],
    //...
],