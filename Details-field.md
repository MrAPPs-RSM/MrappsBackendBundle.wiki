```php
$detailsOptions = [
        ['id' => 1, 'titolo' => 'TITOLO 1', 'descrizione' => 'DESCRIZIONE 1'],
        ['id' => 2, 'titolo' => 'titolo 2', 'descrizione' => 'descrizione 2'],
        ['id' => 3, 'titolo' => 'TiToLo 3', 'descrizione' => 'DeScRiZiOnE 3'],
    ];

    $fields = [
        ['title' => 'Details', 'type' => 'details', 'name' => 'details', 'required' => false,
            'structure' => [

                ['type' => 'text', 'name' => 'id', 'title' => 'id', 'visible' => false],
                ['type' => 'text', 'name' => 'titolo', 'title' => 'Titolo dettaglio'],
                ['type' => 'textarea', 'name' => 'descrizione', 'title' => 'Descrizione dettaglio'],

            ],
            'value' => $detailsOptions,
            'disable_add' => false,
            'disable_edit' => false,
            'disable_delete' => false,
            'max' => 5,
            ],
    ];
```