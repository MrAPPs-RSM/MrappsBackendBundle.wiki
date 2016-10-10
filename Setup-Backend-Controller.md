# Setup Backend Controller

## Category Controller example

```php
<?php

namespace ErbozetaBundle\Controller;

use ErbozetaBundle\Entity\Category;
use ErbozetaBundle\Entity\CategoryLang;
use Mrapps\BackendBundle\Annotation\Sidebar;
use Mrapps\BackendBundle\Classes\Utils as BackendUtils;
use Mrapps\BackendBundle\Controller\BaseBackendController;
use Mrapps\BackendBundle\Entity\TranslatedEntity;
use Sensio\Bundle\FrameworkExtraBundle\Configuration\Method;
use Sensio\Bundle\FrameworkExtraBundle\Configuration\Route;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;

/**
 * @Route("{_locale}/panel/category")
 * @Sidebar("categorie", label="Categorie", visible=true)
 */
class CategoryController
    extends BaseBackendController
{
```

## attributes

```php
    private $pageTitle = 'Manage Categories';

    private $tableColumns = [[
        'title'           => 'ID',
        'type'            => 'id',
        'name'            => 'id',
        'filterable'      => false,
        'sortable'        => false,
        'visible'         => true,
    ],...];

    private $defaultSorting = [
        'id' => 'asc'
    ];

    private $defaultFilter  = [];

    private $breadcrumb = [
        'type' => 'url',
        'url'  => 'asda'
    ];
```

## Create new category

```php
    /**
     * @Route("/new", name="app_backend_categorie_new")
     * @Method({"GET"})
     * @Sidebar(
     *      "new_categorie",
     *      label="Crea Categorie",
     *      parent="categorie",
     *      visible=true,
     *      weight=3,
     *      icon="icon-layers"
     * )
     */
    public function newAction(Request $request);
```

## List all categories

```php
    /**
     * @Route("/list", name="app_backend_categorie_list")
     * @Method({"GET"})
     * @Sidebar(
     *      "list_categorie",
     *      label="Elenco Categorie",
     *      parent="categorie",
     *      visible=true,
     *      weight=3,
     *      icon="icon-layers"
     * )
     */
    public function listAction(Request $request);
```

## Save action

```php
    /**
     * @Route("/save", name="app_backend_categorie_save")
     * @Method({"POST"})
     */
    public function saveAction(Request $request);
```

## Delete action

```php
    /**
     * @Route("/delete", name="app_backend_categorie_delete")
     * @Method({"DELETE"})
     */
    public function removeAction(Request $request, $id = null);
```

## Edit category

```php
    /**
     * @Route("/edit/{id}", name="app_backend_categorie_edit")
     * @Method({"GET"})
     */
    public function editAction(Request $request, $id = null);
```

## Show item

```php
    /**
     * @Route("/data", name="app_backend_categorie_data")
     * @Method({"GET"})
     */
    public function dataAction(Request $request);
```

## End of class

```php
}
```