When dealing with a lot of menu items, authorization checks, badges filled by values from the database,... the sidebar can become a little bit heavier. By utilising caching, we can make this process a bit lighter.

If you have a static sidebar, which is the same for everybody, you can change the `sidebar.cache.method` option to `static`. If the sidebar can be different for every logged in user, you should set the config setting to `user-based`.

If you are using different classes inside your sidebar class (for example to get the user rights), you will have to tell the sidebar which properties should be cached: the class should implement `Serializable` and use the `Maatwebsite\Sidebar\Traits\CacheableTrait` trait. To indicate what should be cached you have to set those property names inside `$cacheables`: mostly this will only be `menu`.

```php
use Serializable;
use Maatwebsite\Sidebar\Menu;
use Maatwebsite\Sidebar\Sidebar;
use Illuminate\Contracts\Auth\Guard;
use Maatwebsite\Sidebar\Traits\CacheableTrait;

class AdministrationSidebar implements Sidebar, Serializable
{
    use CacheableTrait;

    /**
     * @var User
     */
    protected $user;

    /**
     * @var
     */
    protected $guard;

    /**
     * @var
     */
    protected $menu;

    /**
     * @var array
     */
    protected $cacheables = [
        'menu'
    ];

    /**
     * @param Menu  $menu
     * @param Guard $guard
     */
    public function __construct(Menu $menu, Guard $guard)
    {
        $this->menu  = $menu;
        $this->guard = $guard;
        $this->user  = $guard->user();
    }

    /**
     * Build the sidebar
     */
    public function build()
    {
        // Build menu
    }

    /**
     * @return Menu
     */
    public function getMenu()
    {
        return $this->menu;
    }
}
```