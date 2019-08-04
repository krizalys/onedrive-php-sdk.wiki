Krizalys\Onedrive\Proxy\HashesProxy
===============

A proxy to a \Microsoft\Graph\Model\Hashes instance.




* Class name: HashesProxy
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


### $crc32Hash

    public string $crc32Hash

The CRC32 hash.



* Visibility: **public**


### $quickXorHash

    public string $quickXorHash

The quick XOR hash.



* Visibility: **public**


### $sha1Hash

    public string $sha1Hash

The SHA1 hash.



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


