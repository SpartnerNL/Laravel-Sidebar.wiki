You can register one (or multiple) sidebar(s) inside your ServiceProvider by calling the `register` method on the `Maatwebsite\Sidebar\SidebarManager`.

```php

use Maatwebsite\Sidebar\SidebarManager;
use Illuminate\Support\ServiceProvider;

class YourServiceProvider extends ServiceProvider
{
     /**
     * @param SidebarManager $manager
     * @param Guard          $guard
     */
    public function boot(SidebarManager $manager)
    {
        $manager->register('App\YourSidebar');
    }
```