### An example of a storage description with pre-known fields.
```php
$storageList = new StorageList(array(
    'key1' => 'value1',
    'key2' => 'value2',
));
```
### An example of a repository description with initialization of fields by input data.
```php
class MyStorageList extends StorageList
{

    /**
     * Initializes and sets the list.
     */
    protected function initList()
    {
        $data = json_decode($this->getInitData(), true);
        $this->setList($data);
    }
}

$storageList = new MyStorageList('{"key1":"value1","key2":"value2"}');
```
### Examples of using.
```php
/**
 * Gets a value from the storage for supported field.
 */
$value = $storageList->get('key2');
```