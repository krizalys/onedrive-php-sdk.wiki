Krizalys\Onedrive\Definition\Parameter\QueryStringParameterDefinition
===============

An implementation for a query string parameter definition.




* Class name: QueryStringParameterDefinition
* Namespace: Krizalys\Onedrive\Definition\Parameter
* Parent class: [Krizalys\Onedrive\Definition\Parameter\AbstractParameterDefinition](Krizalys-Onedrive-Definition-Parameter-AbstractParameterDefinition)





Properties
----------


### $injector

    private \Krizalys\Onedrive\Parameter\Injector\InjectorInterface $injector





* Visibility: **private**


### $serializer

    private \Krizalys\Onedrive\Serializer\SerializerInterface $serializer





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Definition\Parameter\AbstractParameterDefinition::__construct(\Krizalys\Onedrive\Parameter\Injector\InjectorInterface $injector, \Krizalys\Onedrive\Serializer\SerializerInterface $serializer)

Constructor.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\Parameter\AbstractParameterDefinition](Krizalys-Onedrive-Definition-Parameter-AbstractParameterDefinition)


#### Arguments
* $injector **[Krizalys\Onedrive\Parameter\Injector\InjectorInterface](Krizalys-Onedrive-Parameter-Injector-InjectorInterface)** - The injector.
* $serializer **[Krizalys\Onedrive\Serializer\SerializerInterface](Krizalys-Onedrive-Serializer-SerializerInterface)** - The serializer.



### serializeValue

    string Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface::serializeValue(mixed $value)

Serializes a given value into a string using this instance.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface](Krizalys-Onedrive-Definition-Parameter-ParameterDefinitionInterface)


#### Arguments
* $value **mixed** - The value to serialize.



### injectValue

    \Krizalys\Onedrive\Definition\Parameter\mixed[string] Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface::injectValue(\Krizalys\Onedrive\Definition\Parameter\mixed[string] $values, mixed $value)

Injects a given value into a given array of values.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface](Krizalys-Onedrive-Definition-Parameter-ParameterDefinitionInterface)


#### Arguments
* $values **Krizalys\Onedrive\Definition\Parameter\mixed[string]** - The array of values.
* $value **mixed** - The value to inject.


