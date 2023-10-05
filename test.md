# String

Type: `object`

<i id="">path: #</i>

**_Properties_**

 - <b id="#/properties/Type">Type</b> `required`
	 - ### Refined Type
	 - _For type "Number", further differentiate between integer and float._
	 - Type: `string`
	 - <i id="/properties/Type">path: #/properties/Type</i>
	 - The value is restricted to the following: 
		 1. _"String"_
 - <b id="#/properties/PropRelations">PropRelations</b> `required`
	 - ### Relations between Properties
	 - _Properties are chained by boolean operators. By default, through the AND operator all properties must apply. OR or XOR operators for properties are also possible._
	 - Type: `string`
	 - <i id="/properties/PropRelations">path: #/properties/PropRelations</i>
	 - The value is restricted to the following: 
		 1. _"AND"_
		 2. _"OR"_
		 3. _"XOR"_
 - <b id="#/properties/Properties">Properties</b>
	 - Type: `array`
	 - <i id="/properties/Properties">path: #/properties/Properties</i>
		 - **_Items_**
		 - #### Properties
		 - Type: `object`
		 - <i id="/properties/Properties/items">path: #/properties/Properties/items</i>
		 - **_Properties_**
# minLength

Type: `object`

# minLength

Type: `object`

<i id="">path: #</i>

**_Properties_**

 - <b id="#/properties/Property">Property</b>
	 - ### Property
	 - Type: `string`
	 - <i id="/properties/Property">path: #/properties/Property</i>
	 - The value is restricted to the following: 
		 1. _"minLength"_
 - <b id="#/properties/Value">Value</b>
	 - ### Value
	 - Type: `integer`
	 - <i id="/properties/Value">path: #/properties/Value</i>

_Generated with [json-schema-md-doc](https://brianwendt.github.io/json-schema-md-doc/)_
_Generated with [json-schema-md-doc](https://brianwendt.github.io/json-schema-md-doc/)_