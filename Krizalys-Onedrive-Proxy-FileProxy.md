Krizalys\Onedrive\Proxy\FileProxy
===============

A proxy to a \Microsoft\Graph\Model\File instance.




* Class name: FileProxy
* Namespace: Krizalys\Onedrive\Proxy
* Parent class: [Krizalys\Onedrive\Proxy\EntityProxy](Krizalys-Onedrive-Proxy-EntityProxy)





Properties
----------


### $graph

    protected \Microsoft\Graph\Graph $graph





* Visibility: **protected**


### $entity

    protected \Microsoft\Graph\Model\Entity $entity





* Visibility: **protected**


### $hashes

    public \Krizalys\Onedrive\Proxy\HashesProxy $hashes

The hashes.



* Visibility: **public**


### $mimeType

    public string $mimeType

The MIME type.



* Visibility: **public**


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


