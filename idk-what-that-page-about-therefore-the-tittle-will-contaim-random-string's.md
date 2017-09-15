sampley of effect add/remove/change type
```lua
        local e1=Effect.CreateEffect(c)
        e1:SetType(EFFECT_TYPE_SINGLE)
        e1:SetCode(EFFECT_ADD_TYPE)
        e1:SetValue(TYPE_XYZ)
        e1:SetOperation(function(scard,sumtype,tp)return sumtype==SUMMON_TYPE_XYZ end)
        c:RegisterEffect(e1)
```

when using Card.IsType with any specific special summon method like fusion/synchro/xyz/link~/and maybe ritual~, you may include the scard (card summoned) and the reason player, therefore:

```lua
    c:IsType(TYPE) --stardant istype
    c:IsType(TYPE,SUMMON_TYPE,sc,tp) --Summon type istype
```

similiar behavior apply with Card.IsRace and Card.IsAttribute.