# Wardley Mapping Sassy Script v1.0 [Draft]
The WMSS specifications allow Wardley Mappers to express Map As Code in a contextual manner.

> **Format**
> 1. _User Need_
> 2. _Code Syntax_
> 3. Example(s)
> 4. Illustration(s) (if any)

## Specifications

### Set the Title on a map

_Code Syntax_

```title``` <title text>

_Example(s)_

```title``` My First Wardley Map

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/58258d5e-b14b-40bf-9b8e-d744811a23d5" width="50%">

### Create an Anchor

_Code Syntax_

```anchor``` Name ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10>

_Example(s)_

```anchor``` Business ```@visibility:```9 ```@stage:```1 ```@maturity:```7

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/eeb0b464-dd2a-4754-9cf9-f0c3fcf69b6e" width="50%">

### Create a Component

_Code Syntax_

```component``` Name ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```component``` Cup of Tea ```@visibility:```8 ```@stage:```3 ```@maturity:```7 ```label``` ```@x:```-80 ```@y:```3

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/5cd9524c-9442-467e-ada7-c4eef2ce1be1" width="50%">

### Link Components

_Code Syntax_

*  Anchor```--```End Component
* Start Component```--```End Component

_Example(s)_

* Business```--```Cup of Tea
* Cup of Tea```--```Cup

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/3904c050-dda4-4b86-a275-2fec6c5f82a4" width="50%">

### Evolve a Component

_Code Syntax_

```evolve``` Name ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```evolve``` Kettle ```@stage:```3 ```@maturity:```7 ```label``` ```@x:```16 ```@y:```7

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/414ae93c-9619-4ff8-9adb-2a6a15b4e450" width="50%">

### Evolve a Component with New Name

_Code Syntax_

```evolve``` Name```->```New Name ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```evolve``` Kettle```->```Standard Kettle ```@stage:```4 ```@maturity:```2 ```label``` ```@x:```16 ```@y:```7


_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/c667b85d-e5e5-41af-9b0f-c5ff77b06516" width="50%">

### Inertia
> _An inertia is shown on the map for an evolving component that is likely to face resistance to change._

_Code Syntax_

* ```evolve``` Name ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset> ```inertia``` ```@position:```<0 to 1>

* ```evolve``` Name```->```New Name ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset> ```inertia``` ```@position:```<0 to 1>

_Example(s)_

* ```evolve``` Kettle```@stage:```4 ```@maturity:```8 ```label``` ```@x:```16 ```@y:```7 ```inertia``` ```@position:```0.5

* ```evolve``` Kettle```->```Standard Kettle ```@stage:```4 ```@maturity:```8 ```label``` ```@x:```16 ```@y:```7 ```inertia``` ```@position:```0.5

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/3df8919b-dd24-469d-9dc9-7425facdce9c" width="50%">

### Create a Market

_Code Syntax_

```market``` Name ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```market``` Water Marketplace ```@visibility:```8 ```@stage:```4 ```@maturity:```2 ```label``` ```@x:```16 ```@y:```7

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/47142b08-3497-4713-97d2-dc355071765a" width="50%">

### Flow
> _The flow of information, knowledge, risk, financials, physical, social etc._

_Code Syntax_

Start Component```==```End Component ```@color:```<name/hex> ```@transparency:```<0 to 1>

_Example(s)_

Cup of Tea```==```Hot Water ```@color:```blue ```@transparency:```0.7

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/1069d285-d60f-4fb4-b039-321c6e5d3dcf" width="50%">

### Link Components With Link Label
> _The quantitative or qualitative information about the flow of information, risk, financials etc. can be captured while linking the components._

_Code Syntax_

Start Component```-'insert link label'-```End Component

_Example(s)_

Hot Water-'$0.10'-Kettle

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/50d8e726-69de-4605-81a9-f911bde2da13" width="50%">

### Pipeline
> _A pipeline consists of multiple candidate components that are alternatives to each other or complement each other._
> _A component can be set as a pipeline with an option to add alternative components within the pipeline._

_Code Syntax_

1. Without alternatives

- ```pipeline``` Component Name

2. With alternatives

- ```pipeline``` Component Name ```@start-stage:```<1 to 4> ```@start-maturity:```<0 to 10> ```@end-stage:```<1 to 4> ```@end-maturity:```<0 to 10>

_Example(s)_

1. Without alternatives

- ```pipeline``` Tea

2. With alternatives

- ```pipeline``` Tea ```@start-stage:```4 ```@start-maturity:```0 ```@end-stage:```4 ```@end-maturity:```7

_Illustration(s)_

1. Without alternatives

<img src="https://github.com/manishandankar/WMSS/assets/29952952/5d67ec7c-1af8-43a5-a657-0064f03fd354" width="50%">

2. With alternatives

<img src="https://github.com/manishandankar/WMSS/assets/29952952/121dba86-147a-416d-b420-7c6396088fc1" width="50%">

### Ecosystem

_Code Syntax_

```ecosystem``` Name ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```ecosystem``` Water Ecosystem ```@visibility:```8 ```@stage:```4 ```@maturity:```2 ```label``` ```@x:```16 ```@y:```7

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/c713a8f7-6d43-49e9-8832-1533a817069b" width="50%">

### Build, Buy, and Outsource

_Code Syntax_

* ```build``` Component Name

* ```buy``` Component Name

* ```outsource``` Component Name

_Example(s)_

* ```build``` Kettle

* ```buy``` Cup of Tea

* ```outsource``` Water

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/abbee32b-c9b7-404e-9adc-9fa3653bc1a8" width="50%">

### Stages of Evolution
> _The four stages 1, 2, 3 and 4 of evolution can be labelled in the following categories:_
> 1. _Activities_
> 2. _Practices_
> 3. _Data_
> 4. _Knowledge_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/68019163-ea35-4518-8df6-1b294879684b" width="50%">

_Code Syntax_

* ```evolution``` First```->```Second```->```Third```->```Fourth

OR

* ```evolution``` ```@activities```

* ```evolution``` ```@practices```

* ```evolution``` ```@data```

* ```evolution``` ```@knowledge```

* ```evolution``` ```@activities``` ```@practices``` ```@data``` ```@knowledge```

_Example(s)_

* ```evolution``` Genesis```->```Custom-Built```->```Product(+Rental)```->```Commodity(+Utility)

* ```evolution``` Novel```->```Emerging```->```Good```->```Best

* ```evolution``` Unmodelled```->```Divergent```->```Convergent```->```Modelled

* ```evolution``` Concept```->```Hypothesis```->```Theory```->```Accepted

OR

* ```evolution``` ```@activities```

* ```evolution``` ```@practices```

* ```evolution``` ```@data```

* ```evolution``` ```@knowledge```

* ```evolution``` ```@activities``` ```@practices``` ```@data``` ```@knowledge```

_Illustration(s)_

* Default: _Activities_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/02b90c65-b129-42fb-bc2a-761b5c7529be" width="50%">

* Custom Labels

<img src="https://github.com/manishandankar/WMSS/assets/29952952/eb42f50d-e959-4944-8087-72ae6988d678" width="50%">

### Add Note

_Code Syntax_

```note``` Note Text ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10>

_Example(s)_

```note``` +Future Development ```@visibility:```8 ```@stage:```2 ```@maturity:```0.25

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/2ab3ad0d-5fbd-4601-aad1-61b28c6ee982" width="50%">

### Map Style

_Code Syntax_

```style``` Style Name

_Example(s)_

```style``` ```@wardley```

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/2654c472-b68e-45d5-b3c4-05797b555a8a" width="50%">

### Constraint
> _A limitation from one component to another._

_Code Syntax_

Start Component```|--|```End Component ```@weight:```<numeric_value>

_Example(s)_

* Business```|--|```Cup of Tea

* Cup of Tea```|--|```Cup ```@weight:```12

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/8233de45-bd3c-4a76-a651-1fd5f3dda49c" width="50%">

### Focus Area

_Code Syntax_

```focus``` Name [Component1, Component2, ….] ```@style:``` <fill/hatch/crosshatch/dots> ```@transparency:```<0 to 1> ```@pitch:```<numeric_value> ```@color:```<name/hex> ```@angle:```<degrees> ```@border:```<numberic_value> ```@border-color:```<name/hex> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```focus``` Become A Tea King [Cup, Tea, Water] ```@style:```hatch ```@transparency:```1 ```@pitch:```20 ```@color:```green ```@angle:```45 ```@border:```2 ```@border-color:```green ```label``` ```@x:```80 ```@y:```-5

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/d8900231-a1c0-4d41-b39d-afadcc92af4e" width="50%">

### Accelerator/Decelerator

_Code Syntax_

* ```accelerator``` Component Name ```@x:```<X_offset> ```@y:```<Y_offset> ```label``` Label Name

* ```decelerator``` Component Name ```@x:```<X_offset> ```@y:```<Y_offset> ```label``` Label Name

_Example(s)_

* ```accelerator``` Platform ```@x:```10 ```@y:```2 ```label``` Open

* ```decelerator``` Compute ```@x:```2 ```@y:```2 ```label``` Fear, uncertainty & doubt

_Illustration(s)_

* Accelerator

<img src="https://github.com/manishandankar/WMSS/assets/29952952/495c6d2c-9115-4c46-8ff5-4f8ac8ebc341" width="50%">

* Decelerator

<img src="https://github.com/manishandankar/WMSS/assets/29952952/99db2dff-3b8f-4c78-8dde-4f43fdb5a6a0" width="50%">

### Abstracted Component

_Code Syntax_

```component``` Name ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset> ```abstracted```

_Example(s)_

```component``` Runtime ```@visibility:```8 ```@stage:```3 ```@maturity:```7 ```label``` ```@x:```80 ```@y:```3 ```abstracted```

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/8c3c2577-5e36-400a-b8c1-55e584613365" width="50%">

### Future Consensus On the Adoption Of A Component

_Code Syntax_

```component``` Name ```@visibility:```<9 to 1> ```@stage:```<1 to 4> ```@maturity:```<0 to 10> ```@consensus:```<minority/equal/majority> ```label``` ```@x:```<X_offset> ```@y:```<Y_offset>

_Example(s)_

```component``` Serverless ```@visibility:```8 ```@stage:```4 ```@maturity:```3 ```@consensus:```majority ```label``` ```@x:```80 ```@y:```3

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/175f5815-8021-4bcb-8b0e-aed09114ec83" width="50%">

### Exclusive Pipeline
> _An exclusive pipeline consists of multiple candidate components that are alternatives to each other, and a choice of one means rejection of other alternatives._
> _A component can be set as an exclusive pipeline with an option to add alternative components within the pipeline._

_Code Syntax_

1. Without alternatives

* ```pipeline``` Component Name ```exclusive```

2. With alternatives

* ```pipeline``` Component Name ```@start-stage:```<1 to 4> ```@start-maturity:```<0 to 10> ```@end-stage:```<1 to 4> ```@end-maturity:```<0 to 10> ```exclusive```

_Example(s)_

1. Without alternatives

* ```pipeline``` Tea ```exclusive```

2. With alternatives

* ```pipeline``` Tea ```@start-stage:```4 ```@start-maturity:```0 ```@end-stage:```4 ```@end-maturity:```7 ```exclusive```

_Illustration(s)_

1. Without alternatives

<img src="https://github.com/manishandankar/WMSS/assets/29952952/b2e19335-dea5-421b-a231-312486191596" width="50%">

2. With alternatives
<img src="https://github.com/manishandankar/WMSS/assets/29952952/b6115c5b-5701-42eb-a381-912e98eee9a1" width="50%">

### Arrow Head on Component Links

_Code Syntax_

* Anchor```-->```End Component

* Start Component```<--```End Component

* Start Component```-->```End Component

_Example(s)_

Kettle-->Power

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/d0a157ec-78cd-43f9-bf60-a78255f73c2a" width="50%">

### Layers
> _Imagine a map that consists of many layers, overlayed to show specific features on the map. Ex: Lakes only layer._

_Code Syntax_

```#layer``` Layer Name

_...elements on the map that must be part of the layer..._

```#endlayer```

_Example(s)_

```#layer``` Business Layer 

```anchor``` Business ```@visibility:```9 ```@stage:```1 ```@maturity:```7

```component``` Cup of Tea ```@visibility:```8 ```@stage:```3 ```@maturity:```7 ```label``` ```@x:```80 ```@y:```3

Business```--```Cup of Tea

```#endlayer```

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/35668ba0-a90c-4454-ae8e-130887d660d0" width="50%">

### Annotations

_Code Syntax_

```annotation``` Name/Number [(y1,x1),(y2,x2),…] First Annotation Text.

```annotation``` Name/Number [(y'1,x'1),(y'2,x'2),…]  Second Annotation Text.

```annotations``` ```@x:```<X_offset_from_origin> ```@y:```<Y_offset_from_origin>]

_Example(s)_

```annotation``` 1 [(0.43,0.49),(0.16,0.79)] Standardising power allows Kettles to evolve faster.

```annotation``` 2 [(0.45, 0.78)] Hot water is obvious and well known.

```annotations``` ```@x:```0.15 ```@y:```0.03

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/ff4925a3-913f-4ac2-b98a-4f6359fb95f6" width="50%">

### Basic Shapes

_Code Syntax_

```shape``` Name ```@type:```<circle, triangle, rectangle, polygon, block-arrow..etc> ```@properties:```[```@name:```value, ```@name:```value,…]

_Example(s)_

```shape``` Pioneer ```@type:```rectangle ```@properties:```[```@width:```100, ```@length:```200]

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/cc9ff9ae-cc79-4733-a0ef-cc0f20df60a1" width="50%">

### Link A Sub-Map To A Component In A Parent Map
> _Add a reference link to a submap. A component becomes a link to another Wardley Map._

_Code Syntax_

```submap``` ```@component:```Component Name ```@url:```\[Short Title\]\(URL\)

_Example(s)_

```submap``` ```@component:```Website ```@url:```\[This is a short title of a sub-map\]\(https://{fqdn}/.../\{sub_map_identifier\}\)

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/4cb29ed5-ca46-4001-a08e-5c062c18f543" width="50%">

### Legends

_Code Syntax_

TBD

_Example(s)_

TDB

_Illustration(s)_

<img src="https://github.com/manishandankar/WMSS/assets/29952952/cfaf41b2-10dd-477e-9351-66de51653361" width="50%">

### Shorthand for some of the keywords for WMSS

_Code Syntax_

> _Visibilty_

```@v``` = ```@visibility``` 

> _Stage_

```@s``` = ```@stage```  

> _Maturity_

```@m``` = ```@maturity```

> _Start Stage_

```@ss``` = ```@start-stage``` 

> _Start Maturity_

```@sm``` = ```@start-maturity``` 

> _End Stage_

```@es``` = ```@end-stage``` 

> _End Maturity_

```@em``` = ```@end-maturity``` 

> _Position_

```@p``` = ```@position```

> _Weight_

```@wt``` = ```@weight```

> _Label Alternate Use_

```label``` ```@auto``` 

_Instead of_ 

```label``` ```@x:```<X_offset> ```@y:```<Y_offset> 

> _Style_

```@stl``` = ```@style```

> _Transparency_
 
```@t``` = ```@transparency```

> _Pitch_

```@pch`` = ```@pitch```

> _Color_

```@c``` = ```@color```

> _Angle_

```@a``` = ```@angle```

> _Border_

```@b``` = ```@border```

> _Border Color_

```@bc``` = ```@border-color```

> _Consensus_

```@cns``` = ```@consensus```

_Example(s)_

```component``` Kettle ```@v:```5 ```@s:```2 ```@m:```2 ```label``` ```@auto```

```pipeline``` Kettle ```@ss:```3 ```@sm:```2 ```@es:```4 ```@em:```9

Cup of Tea```|--|```Cup ```@wt:```12

```evolve``` Kettle```->```Standard Kettle ```@s:```2 ```@m:```2 ```label``` ```@auto``` ```inertia``` ```@p:```0.5

```focus``` [Cup, Tea, Water] ```@stl:```hatch ```@t:```1 ```@pch:```20 ```@c:```green ```@a:```45 ```@b:```2 ```@bc:```green

```component``` Serverless ```@v:```8 ```@s:```4 ```@m:```3 ```@cns:```majority ```label``` ```@x:```80 ```@y:```3

_Illustration(s)_

None