Krizalys\Onedrive\Definition\ServiceDefinition
===============

A service definition.




* Class name: ServiceDefinition
* Namespace: Krizalys\Onedrive\Definition
* This class implements: [Krizalys\Onedrive\Definition\ServiceDefinitionInterface](Krizalys-Onedrive-Definition-ServiceDefinitionInterface)




Properties
----------


### $resourceDefinitions

    private \Krizalys\Onedrive\Definition\ResourceDefinitionInterface[string] $resourceDefinitions





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Definition\ServiceDefinition::__construct(\Krizalys\Onedrive\Definition\ResourceDefinitionInterface[string] $resourceDefinitions)

Constructor.



* Visibility: **public**


#### Arguments
* $resourceDefinitions **Krizalys\Onedrive\Definition\ResourceDefinitionInterface[string]** - The resource definitions.



### getResourceDefinition

    \Krizalys\Onedrive\Definition\ResourceDefinitionInterface Krizalys\Onedrive\Definition\ServiceDefinitionInterface::getResourceDefinition(string $name)

Gets a resource definition given a name.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\ServiceDefinitionInterface](Krizalys-Onedrive-Definition-ServiceDefinitionInterface)


#### Arguments
* $name **string** - The name.


