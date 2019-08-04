Krizalys\Onedrive\Definition\ResourceDefinition
===============

A resource definition.




* Class name: ResourceDefinition
* Namespace: Krizalys\Onedrive\Definition
* This class implements: [Krizalys\Onedrive\Definition\ResourceDefinitionInterface](Krizalys-Onedrive-Definition-ResourceDefinitionInterface)




Properties
----------


### $operationDefinitions

    private \Krizalys\Onedrive\Definition\OperationDefinitionInterface[string] $operationDefinitions





* Visibility: **private**


### $resourceDefinitions

    private \Krizalys\Onedrive\Definition\ResourceDefinitionInterface[string] $resourceDefinitions





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Definition\ResourceDefinition::__construct(\Krizalys\Onedrive\Definition\OperationDefinitionInterface[string] $operationDefinitions, \Krizalys\Onedrive\Definition\ResourceDefinitionInterface[string] $resourceDefinitions)

Constructor.



* Visibility: **public**


#### Arguments
* $operationDefinitions **Krizalys\Onedrive\Definition\OperationDefinitionInterface[string]** - The operation definitions.
* $resourceDefinitions **Krizalys\Onedrive\Definition\ResourceDefinitionInterface[string]** - The resource definitions.



### getOperationDefinition

    \Krizalys\Onedrive\Definition\OperationDefinitionInterface Krizalys\Onedrive\Definition\ResourceDefinitionInterface::getOperationDefinition(string $name)

Gets an operation definition given a name.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\ResourceDefinitionInterface](Krizalys-Onedrive-Definition-ResourceDefinitionInterface)


#### Arguments
* $name **string** - The name.



### getResourceDefinition

    \Krizalys\Onedrive\Definition\ResourceDefinitionInterface Krizalys\Onedrive\Definition\ResourceDefinitionInterface::getResourceDefinition(string $name)

Gets a resource definition given a name.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\ResourceDefinitionInterface](Krizalys-Onedrive-Definition-ResourceDefinitionInterface)


#### Arguments
* $name **string** - The name.


