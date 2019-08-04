Krizalys\Onedrive\Parameter\ParameterDefinitionCollection
===============

A parameter definition collection.




* Class name: ParameterDefinitionCollection
* Namespace: Krizalys\Onedrive\Parameter
* This class implements: [Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface](Krizalys-Onedrive-Parameter-ParameterDefinitionCollectionInterface)




Properties
----------


### $parameterBuilder

    private \Krizalys\Onedrive\Parameter\ParameterBuilderInterface $parameterBuilder





* Visibility: **private**


### $parameterDefinitions

    private \Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface[string] $parameterDefinitions





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Parameter\ParameterDefinitionCollection::__construct(\Krizalys\Onedrive\Parameter\ParameterBuilderInterface $parameterBuilder, \Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface[string] $parameterDefinitions)

Constructor.



* Visibility: **public**


#### Arguments
* $parameterBuilder **[Krizalys\Onedrive\Parameter\ParameterBuilderInterface](Krizalys-Onedrive-Parameter-ParameterBuilderInterface)** - The parameter builder.
* $parameterDefinitions **Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface[string]** - The parameter definitions.



### buildOptions

    \Krizalys\Onedrive\Parameter\mixed[string] Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface::buildOptions(\Krizalys\Onedrive\Parameter\mixed[string] $options)

Builds options.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Parameter\ParameterDefinitionCollectionInterface](Krizalys-Onedrive-Parameter-ParameterDefinitionCollectionInterface)


#### Arguments
* $options **Krizalys\Onedrive\Parameter\mixed[string]** - The options.


