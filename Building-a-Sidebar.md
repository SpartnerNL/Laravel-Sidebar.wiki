Building a new Sidebar is very easy. You can easily call the builder inside a view creator (http://laravel.com/docs/5.0/views#view-composers) and define all the groups and items in there. 

The `Maatwebsite\Sidebar\Builder` class is an interface and a `DefaultBuilder` is bound. This allows the builder implementation to be swapped to an own implementation or to apply decorators like the `CacheDecorator` which is already implemented in this package.

```php

use Maatwebsite\Sidebar\Builder;

class SidebarCreator
{

/**
     * @var Builder
     */
    private $sidebar;

    /**
     * @param Builder $sidebar
     */
    public function __construct(Builder $sidebar)
    {
        $this->sidebar = $sidebar;
    }

    /**
     * @param $view
     */
    public function create($view)
    {
        $view->menu = $this->sidebar->build(function(\Maatwebsite\Sidebar\Menu $menu {

        });
    }

}
```