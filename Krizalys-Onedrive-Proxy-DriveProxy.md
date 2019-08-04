Krizalys\Onedrive\Proxy\DriveProxy
===============

A proxy to a \Microsoft\Graph\Model\Drive instance.




* Class name: DriveProxy
* Namespace: Krizalys\Onedrive\Proxy
* Parent class: [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)





Properties
----------


### $driveItemResourceDefinition

    private \Krizalys\Onedrive\Definition\ResourceDefinitionInterface $driveItemResourceDefinition





* Visibility: **private**


### $graph

    protected \Microsoft\Graph\Graph $graph





* Visibility: **protected**


### $entity

    protected \Microsoft\Graph\Model\Entity $entity





* Visibility: **protected**


### $driveType

    public string $driveType

The drive type.



* Visibility: **public**


### $owner

    public \Krizalys\Onedrive\Proxy\IdentitySetProxy $owner

The owner.



* Visibility: **public**


### $quota

    public \Krizalys\Onedrive\Proxy\QuotaProxy $quota

The quota.



* Visibility: **public**


### $sharePointIds

    public \Krizalys\Onedrive\Proxy\SharepointIdsProxy $sharePointIds

The SharePoint IDs.



* Visibility: **public**


### $system

    public \Krizalys\Onedrive\Proxy\SystemFacetProxy $system

The system facet.



* Visibility: **public**


### $items

    public array<mixed,\Krizalys\Onedrive\Proxy\DriveItemProxy> $items

The items.



* Visibility: **public**


### $list

    public \Krizalys\Onedrive\Proxy\GraphListProxy $list

The list.



* Visibility: **public**


### $root

    public \Krizalys\Onedrive\Proxy\DriveItemProxy $root

The root.



* Visibility: **public**


### $special

    public \Krizalys\Onedrive\Proxy\DriveItemProxy $special

The special.



* Visibility: **public**


### $createdBy

    public \Krizalys\Onedrive\Proxy\IdentitySetProxy $createdBy

The "created by" identity set.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $createdDateTime

    public \DateTime $createdDateTime

The created date/time.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $description

    public string $description

The description.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $eTag

    public string $eTag

The ETag.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $lastModifiedBy

    public \Krizalys\Onedrive\Proxy\IdentitySetProxy $lastModifiedBy

The "last modified by" identity set.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $lastModifiedDateTime

    public \DateTime $lastModifiedDateTime

The last modified date/time.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $name

    public string $name

The name.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $parentReference

    public \Krizalys\Onedrive\Proxy\ItemReferenceProxy $parentReference

The parent reference.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $webUrl

    public \Krizalys\Onedrive\Proxy\UserProxy $webUrl

The web URL.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $createdByUser

    public \Krizalys\Onedrive\Proxy\UserProxy $createdByUser

The "created by" user.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $lastModifiedByUser

    public \Krizalys\Onedrive\Proxy\UserProxy $lastModifiedByUser

The "last modified by" user.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)


### $id

    public string $id

The ID.



* Visibility: **public**
* This property is defined by [Krizalys\Onedrive\Proxy\EntityProxy](Krizalys-Onedrive-Proxy-EntityProxy)


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Proxy\EntityProxy::__construct(\Microsoft\Graph\Graph $graph, \Microsoft\Graph\Model\Entity $entity)

Constructor.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Proxy\EntityProxy](Krizalys-Onedrive-Proxy-EntityProxy)


#### Arguments
* $graph **Microsoft\Graph\Graph** - The Microsoft Graph.
* $entity **Microsoft\Graph\Model\Entity** - The entity.



### __get

    mixed Krizalys\Onedrive\Proxy\EntityProxy::__get(string $name)

Getter.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Proxy\EntityProxy](Krizalys-Onedrive-Proxy-EntityProxy)


#### Arguments
* $name **string** - The name.



### getDriveItemById

    \Krizalys\Onedrive\Proxy\DriveItemProxy Krizalys\Onedrive\Proxy\DriveProxy::getDriveItemById(string $itemId)

Gets a drive item by ID from this instance.



* Visibility: **public**


#### Arguments
* $itemId **string** - The drive item ID.



### getDriveItemByPath

    \Krizalys\Onedrive\Proxy\DriveItemProxy Krizalys\Onedrive\Proxy\DriveProxy::getDriveItemByPath(string $path)

Gets a drive item by path from this instance.

The path is given as an absolute path from the root of the drive, for
example:

```php
$driveItem = $driveItem->getDriveItemByPath('/path/to/file.txt');
```

* Visibility: **public**


#### Arguments
* $path **string** - The path.



### getRoot

    \Krizalys\Onedrive\Proxy\DriveItemProxy Krizalys\Onedrive\Proxy\DriveProxy::getRoot()

Gets the root of this instance.



* Visibility: **public**



