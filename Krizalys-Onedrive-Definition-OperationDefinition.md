Krizalys\Onedrive\Definition\OperationDefinition
===============

An operation definition.




* Class name: OperationDefinition
* Namespace: Krizalys\Onedrive\Definition
* This class implements: [Krizalys\Onedrive\Definition\OperationDefinitionInterface](Krizalys-Onedrive-Definition-OperationDefinitionInterface)




Properties
----------


### $bodyParameterDefinitions

    private \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface $bodyParameterDefinitions





* Visibility: **private**


### $headerParameterDefinitions

    private \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface $headerParameterDefinitions





* Visibility: **private**


### $queryStringParameterDefinition

    private \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface $queryStringParameterDefinition





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Definition\OperationDefinition::__construct(\Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface $bodyParameterDefinitions, \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface $headerParameterDefinitions, \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface $queryStringParameterDefinitions)

Constructor.



* Visibility: **public**


#### Arguments
* $bodyParameterDefinitions **[Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface](Krizalys-Onedrive-Parameter-ParameterDefinitionCollectionInterface)** - The body parameter definitions.
* $headerParameterDefinitions **[Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface](Krizalys-Onedrive-Parameter-ParameterDefinitionCollectionInterface)** - The header parameter definitions.
* $queryStringParameterDefinitions **[Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface](Krizalys-Onedrive-Parameter-ParameterDefinitionCollectionInterface)** - The query string parameter definitions.



### getBodyParameterDefinitions

    \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface Krizalys\Onedrive\Definition\OperationDefinitionInterface::getBodyParameterDefinitions()

Gets the body parameter definitions.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\OperationDefinitionInterface](Krizalys-Onedrive-Definition-OperationDefinitionInterface)




### getHeaderParameterDefinitions

    \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface Krizalys\Onedrive\Definition\OperationDefinitionInterface::getHeaderParameterDefinitions()

Gets the header parameter definitions.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\OperationDefinitionInterface](Krizalys-Onedrive-Definition-OperationDefinitionInterface)




### getQueryStringParameterDefinitions

    \Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface Krizalys\Onedrive\Definition\OperationDefinitionInterface::getQueryStringParameterDefinitions()

Gets the query string parameter definitions.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\OperationDefinitionInterface](Krizalys-Onedrive-Definition-OperationDefinitionInterface)



