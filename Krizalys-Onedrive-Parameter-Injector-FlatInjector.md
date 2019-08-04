Krizalys\Onedrive\Parameter\Injector\FlatInjector
===============

A class supporting flat parameter injection.




* Class name: FlatInjector
* Namespace: Krizalys\Onedrive\Parameter\Injector
* This class implements: [Krizalys\Onedrive\Parameter\Injector\InjectorInterface](Krizalys-Onedrive-Parameter-Injector-InjectorInterface)




Properties
----------


### $name

    private string $name





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Parameter\Injector\FlatInjector::__construct(string $name)

Constructor.



* Visibility: **public**


#### Arguments
* $name **string** - The name.



### inject

    \Krizalys\Onedrive\Parameter\Injector\mixed[string] Krizalys\Onedrive\Parameter\Injector\InjectorInterface::inject(\Krizalys\Onedrive\Parameter\Injector\mixed[string] $values, mixed $value)

Injects a given value into a given array of values.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Parameter\Injector\InjectorInterface](Krizalys-Onedrive-Parameter-Injector-InjectorInterface)


#### Arguments
* $values **Krizalys\Onedrive\Parameter\Injector\mixed[string]** - The array of values.
* $value **mixed** - The value to inject.


