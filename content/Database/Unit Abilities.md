Unit abilities are a bit of a pain to set up, so here is a quick explainer. Abilities encompass all kinds of passives as well as actives, so the Hulche being able to shoot through Vegetated tiles is an ability, as is the Stone Trap active of the Jaguar unit.

Abilities can be divided into permanent, and transient ones. For example, the Marine has the Amphibious ability at all times, so can embark and disembark without penalty, whereas a unit in the commander radius of a Commander with the Amphibious promotion will only have that ability while inside the commander radius, losing it and gaining it as it moves in and out.

First lets look at a permanent ability, Medjay getting bonus strength when in friendly territory, and more when stationed in a city:

```xml
<?xml version="1.0" encoding="utf-8"?>  
<Database>  
    <Types>
		<Row Type="ABILITY_MEDJAY" Kind="KIND_ABILITY"/>
	</Types>
	<UnitAbilities>
		<Row UnitAbilityType="ABILITY_MEDJAY" Name="LOC_ABILITY_MEDJAY_NAME" Description="LOC_ABILITY_MEDJAY_DESCRIPTION"/>
	</UnitAbilities>
	<UnitAbilityModifiers>
		<Row UnitAbilityType="ABILITY_MEDJAY" ModifierId="MEDJAY_MOD_COMBAT_FRIENDLY_TERRITORY"/>  
		<Row UnitAbilityType="ABILITY_MEDJAY" ModifierId="MEDJAY_MOD_COMBAT_URBAN_PLOT"/>
	</UnitAbilityModifiers>

	<Tags>  
	    <Row Tag="UNIT_CLASS_MEDJAY" Category="UNIT_CLASS"/>
	</Tags>
	<TypeTags>
		<Row Type="UNIT_MEDJAY" Tag="UNIT_CLASS_MEDJAY"/>
		<Row Type="UNIT_MEDJAY_2" Tag="UNIT_CLASS_MEDJAY"/>
		<Row Type="UNIT_MEDJAY_3" Tag="UNIT_CLASS_MEDJAY"/>
	</TypeTags>
	<UnitClass_Abilities>
		<Row UnitAbilityType="ABILITY_MEDJAY" UnitClassType="UNIT_CLASS_MEDJAY"/>
	</UnitClass_Abilities>
</Database>
```

> [!spoiler]- SQL Version
>```sql
>INSERT INTO Types(Type, Kind) VALUES  
('ABILITY_MEDJAY', 'KIND_ABILITY');
>
INSERT INTO UnitClass_Abilities(UnitAbilityType, UnitClassType) VALUES
('ABILITY_MEDJAY', 'UNIT_CLASS_MEDJAY');
>
INSERT INTO UnitAbilities(UnitAbilityType, Name, Description) VALUES
('ABILITY_MEDJAY', 'LOC_ABILITY_MEDJAY_NAME', 'LOC_ABILITY_MEDJAY_DESCRIPTION');
>
INSERT INTO UnitAbilityModifiers(UnitAbilityType, ModifierId) VALUES
('ABILITY_MEDJAY', 'MEDJAY_MOD_COMBAT_FRIENDLY_TERRITORY'),
('ABILITY_MEDJAY', 'MEDJAY_MOD_COMBAT_URBAN_PLOT');
>
INSERT INTO Tags(Tag, Category) VALUES 
('UNIT_CLASS_MEDJAY', 'UNIT_CLASS');
>
INSERT INTO TypeTags(Type, Tag) VALUES 
('UNIT_MEDJAY', 'UNIT_CLASS_MEDJAY'),
('UNIT_MEDJAY_2', 'UNIT_CLASS_MEDJAY'),
('UNIT_MEDJAY_3', 'UNIT_CLASS_MEDJAY');


First, an Ability is defined in *UnitAbilities*. That row might seem to do nothing, but its defaults of  *Inactive* as 0, and *Permanent* as 1 mean this ability is inherent. We then attach a Modifier to that Ability in *UnitAbilityModifiers*. Then we associate the Ability and the Unit through the TypeTags system. We define a tag of category **UNIT_CLASS**, then we associate the Unit with that Tag using `TypeTags`, and associate the Ability with the Tag using `UnitClass_Abilities`.

Now lets look at a dynamically allocated ability, Amina's Bonus on Deserts and Plains. First its granted via a Modifier, on Aminas Trait.

```xml
<Types>
	<Row Type="ABILITY_AMINA_CHECK_FOR_BIOME" Kind="KIND_ABILITY"/>
</Types>
<UnitAbilities>
	<Row UnitAbilityType="ABILITY_AMINA_CHECK_FOR_BIOME" Inactive="true" Name="LOC_TRAIT_LEADER_AMINA_ABILITY_NAME" Description="LOC_ABILITY_AMINA_DESERT_MELEE_DESCRIPTION"/>
</UnitAbilities>

<UnitAbilityModifiers>
	<Row UnitAbilityType="ABILITY_AMINA_CHECK_FOR_BIOME" ModifierId="AMINA_MOD_CHECK_FOR_BIOME"/>
<UnitAbilityModifiers>
```

```xml
<?xml version="1.0" encoding="utf-8"?>  
<GameEffects xmlns="GameEffects">
	<Modifier id="AMINA_LEAD_MOD_CHECK_FOR_BIOME" collection="COLLECTION_PLAYER_UNITS" effect="EFFECT_UNIT_ADJUST_ABILITY">  
	    <Argument name="AbilityType">ABILITY_AMINA_CHECK_FOR_BIOME</Argument>  
	</Modifier>
</GameEffects>
```
Its the Inactive=true that is letting it switch on and off.

There are also ChargedAbilities, but they are sort of weird, and the actions that they allow are hardcoded. For example, the Jaguar stone trap:
```xml
<Types>
	<Row Type="ABILITY_STONE_TRAP" Kind="KIND_ABILITY"/>
</Types>

<UnitAbilityModifiers>
	<Row UnitAbilityType="ABILITY_STONE_TRAP" ModifierId="JAGUAR_SLAYER_MOD_GRANT_ABILITY_CHARGE"/>
</UnitAbilityModifiers>

<UnitAbilities>
	<Row UnitAbilityType="ABILITY_STONE_TRAP" Name="LOC_ABILITY_STONE_TRAP_NAME" Description="LOC_ABILITY_STONE_TRAP_DESCRIPTION"/>
</UnitAbilities>

<ChargedUnitAbilities>  
    <Row UnitAbilityType="CHARGED_ABILITY_STONE_TRAP" RechargeTurns="5"/>  
</ChargedUnitAbilities>

```
 Theres nothing that actually connects the name `CHARGED_ABILITY_STONE_TRAP` to `ABILITY_STONE_TRAP` or to `UNITCOMMAND_STONE_TRAP`, its justs the name. So the only way you could have a unit with the stone trap active is to have them share ABILITY_STONE_TRAP. This means that you couldnt have one in the same age as the Jaguar warrior that had a stone trap with a shorter recharge time, since its shared.

```xml
<?xml version="1.0" encoding="utf-8"?>  
<GameEffects xmlns="GameEffects">
	<Modifier id="JAGUAR_SLAYER_MOD_GRANT_ABILITY_CHARGE" collection="COLLECTION_OWNER" effect="EFFECT_GRANT_UNIT_ABILITY_CHARGE" permanent="true">  
	    <Argument name="ChargedAbilityType">CHARGED_ABILITY_STONE_TRAP</Argument>  
	    <Argument name="Amount">1</Argument>  
	</Modifier>
</GameEffects>
```