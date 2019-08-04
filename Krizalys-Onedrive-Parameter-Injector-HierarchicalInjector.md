Krizalys\Onedrive\Parameter\Injector\HierarchicalInjector
===============

A class supporting hierarchical parameter injection.




* Class name: HierarchicalInjector
* Namespace: Krizalys\Onedrive\Parameter\Injector
* This class implements: [Krizalys\Onedrive\Parameter\Injector\InjectorInterface](Krizalys-Onedrive-Parameter-Injector-InjectorInterface)




Properties
----------


### $path

    private array<mixed,string> $path





* Visibility: **private**


Methods
-------


### __construct

    mixed Krizalys\Onedrive\Parameter\Injector\HierarchicalInjector::__construct(array<mixed,string> $path)

Constructor.



* Visibility: **public**


#### Arguments
* $path **array&lt;mixed,string&gt;** - The path.



### inject

    \Krizalys\Onedrive\Parameter\Injector\mixed[string] Krizalys\Onedrive\Parameter\Injector\InjectorInterface::inject(\Krizalys\Onedrive\Parameter\Injector\mixed[string] $values, mixed $value)

Injects a given value into a given array of values.



* Visibility: **public**
* This method is defined by [Krizalys\Onedrive\Parameter\Injector\InjectorInterface](Krizalys-Onedrive-Parameter-Injector-InjectorInterface)


#### Arguments
* $values **Krizalys\Onedrive\Parameter\Injector\mixed[string]** - The array of values.
* $value **mixed** - The value to inject.


