when on a prochedure, there some function that differ (within a constant)

```lua
    aux.FilterBoolFunctionEx()
    auxFilterBoolFunction()
```

first is used on prochedures when it came to something that may use istype/race/attribute, and any filter may have that structure

```lua
function filter(c,val,scard,sumtp,tp)
    ...
end
```

segond one is stardant and apply anwhere else

similiar goes with

```lua
   aux.NonTunerEx()
   aux.NonTuner()
```