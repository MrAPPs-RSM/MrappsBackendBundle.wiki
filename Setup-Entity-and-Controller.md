## Introduzione

Per ogni Entity che è da esporre attraverso il pannello admin è necessario creare il relativo Controller.

```php
class BackendEntityController extends BaseBackendController
{
```
è possibile specificare a livello di classe o a livello di metodo un'annotation per mostrare la rotta nel menu del backend:

```php
/**
 * @Route("panel/entity")
 * @Sidebar("reference_name", label="entity_label", visible=true, weight=2)
 */
```

al posto di "reference_name" specificare un nome univoco per identificare la voce di menu, in label specificare il testo da mostrare nel menu laterale, weight serve per determinare la posizione della voce nel menu, in più c'è un parametro opzionale "parent" che può essere usato per innestare il menu in un sottoalbero.

Es:

```php
/**
  * @Route("/treeview", name="app_backend_categorie_treeview")
  * @Method({"GET"})
  * @Sidebar("treeview_categorie", label="Vista ad albero", parent="categorie", visible=true, weight=2)
  */
public function treeviewAction(Request $request) {
```

MrappsBackendBundle include i layout per il rendering di form (creazione/modifica) e per gli elenchi.
Tramite il metodo forward è possibile richiamarli passando gli opportuni parametri.

## Creazione / Modifica

```php
return $this->forward('MrappsBackendBundle:Default:__new', array(
    'request' => $request, //Symfony Request
    'title' => $pageTitle, // Titolo della pagina
    'fields'  => $fields, //campi con cui comporre il form
    'linkSave' => $this->generateUrl('save_route'), //rotta per la gestione del salvataggio
    'linkEdit' => $this->generateUrl('entity_edit'), //rotta per l'editing (generalmente è il metodo stesso)
    'create' => false, //indica se è in creazione
    'edit' => true, //indica se è in edit
    'linkBreadcrumb' => ['type' => 'url', 'url' => $breadcrumb], 
    'linkNew' => null, // nel caso si voglia mostrare il pulsante crea direttamente in editing
    'confirmSave' => true, //richiesta di conferma tramite alert in caso affermativo
));
```

Esempi di fields:

```php
[
['type' => 'hidden', 'name' => 'id', 'value' => $id], //necessario per l'edit
['title' => 'Testo', 'type' => 'text', 'name' => 'nome', 'required' => true, 'value' => 'testo'],
['title' => 'Immagine', 'type' => 'image', 'name' => 'image', 'required' => false, 'value' => 'url_immagine'],
]
```