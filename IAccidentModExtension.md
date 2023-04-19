```
  <Operation Class="PatchOperationAddModExtension">
    <xpath>Defs/ThingDef[
      defName="SomeDef" or 
      defName="SomeOtherDef"
    ]</xpath>
    <value>
      <li Class="Industrial_Accidents.IAccidentModExtension">
        <complexity>default = 0</complexity>
        <accidentType>default = null</accidentType>
        <skillDef>default = null</skillDef>
      </li>
    </value>
  </Operation>
```

This mod has 1 mod extension that can be placed 3 places:

- RecipeDefs - Highest Priority
- Recipe Product ThingDefs - Medium Priority
- Production Table Buildings - Lowest Priority

One node is cumulative while the other 2 will over write themselves if on multiple associated mod extensions, so if both the RecipeDef and production table have accidentType the node on RecipeDef will take precedence. The way I tried to set this up should allow for one accident type to apply to everything made on a smithy, while another only targets recipes that produce Go Juice.

The current formula for complexity is:
- Random # 1-20 + cumulative complexity - associated skill

Then applied to a scale from bad to catastrophic. This will likely need to be tweaked, but the goal is that the more inexperienced a pawn is the more likely they will be to have a catastrophic accident.

It also has 3 nodes that do the following:
- int complexity - Gets added to the complexity offset, this node is cumulative across all associated mod extensions as opposed to the other nodes that over write.
- string accidentType - Sets the pool of accidents that can happen, can be over written. At least one of the mod extensions in the chain needs to have this set or the code will not run. Currently available options: industrial, neolithic, cooking, mechanoid, methlab
- SkillDef skillDef - Set the associated skill that get subtracted from the complexity offset, can be over written. All the accident pools have a default SkillDef so this doesn't need to be set.