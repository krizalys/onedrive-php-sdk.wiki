Krizalys\Onedrive\Proxy\GraphListProxy
===============

A proxy to a \Microsoft\Graph\Model\GraphList instance.




* Class name: GraphListProxy
* Namespace: Krizalys\Onedrive\Proxy
* Parent class: [Krizalys\Onedrive\Proxy\BaseItemProxy](Krizalys-Onedrive-Proxy-BaseItemProxy)





Properties
----------


### $graph

    protected \Microsoft\Graph\Graph $graph





* Visibility: **protected**


### $entity

    protected \Microsoft\Graph\Model\Entity $entity





* Visibility: **protected**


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


