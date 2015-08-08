# Basic Models #

**Ingredient** *(tree, + picture):*

* name
* description

**Measure** *(STI: VolumeMeasure, MassMeasure, DiscreteMeasure)*

* name
* equivalent_to :float to basic unit of its specific type

**Technique** *(+ picture)*

* name
* description

**Cocktail** *(tags + picture)*

* *has_many Components*
* *belongs_to Glass*
* *has_many Techniques*

* name
* description :text
* preparation :text

**Component**

* *belongs_to Cocktail*
* *belongs_to Measure*
* *belongs_to Ingredient*

* name
* quantity
* notes :text


**Glass** *(tree?, + picture)*

* name
* description

## Version 0.2 ##
Component: *has_many Component as alternatives*

## Version 0.3 ##

the Component can have SpecificIngredient instead of a generic Ingredient.

**SpecificIngredient**: (+ tags, +picture) 

* *belongs_to Ingredient*
* *belongs_to Vendor*

* name
* description
* ... (to be extended)

**Vendor** (+ picture)

* *has_many SpecificIngredients*

* name
* description
* ... (to be extended)


## Version 0.4 ##

the Component can have tag restriction plus a Ingredient, so it can be one of the following possibilities:

1. Ingredient
2. SpecificIngredient
3. Ingredient + tag restriction (one tag? multiple tags?)
