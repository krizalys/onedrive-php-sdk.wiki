Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface
===============

An interface defining the contract for a parameter definition.




* Interface name: ParameterDefinitionInterface
* Namespace: Krizalys\Onedrive\Definition\Parameter
* This is an **interface**






Methods
-------


### serializeValue

    string Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface::serializeValue(mixed $value)

Serializes a given value into a string using this instance.



* Visibility: **public**


#### Arguments
* $value **mixed** - The value to serialize.



### injectValue

    \Krizalys\Onedrive\Definition\Parameter\mixed[string] Krizalys\Onedrive\Definition\Parameter\ParameterDefinitionInterface::injectValue(\Krizalys\Onedrive\Definition\Parameter\mixed[string] $values, mixed $value)

Injects a given value into a given array of values.



* Visibility: **public**


#### Arguments
* $values **Krizalys\Onedrive\Definition\Parameter\mixed[string]** - The array of values.
* $value **mixed** - The value to inject.


