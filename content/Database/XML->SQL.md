Firaxis uses XML for all their database modding. This was probably generated via a program with a graphical user interface. Us plebs have to do without however, so XML is a pain we have to write by hand. That XML is then transformed inside Civ into SQL commands. Here is an example:
```xml
<GameInfo>    
    <Modifiers>    
       <Row>    
          <ModifierId>PAPAL_PRIMACY_PRESSURE_ON_ADOPTION</ModifierId>  
          <ModifierType>MY_MODIFIER_TYPE</ModifierType>    
       </Row>    
    </Modifiers>    
    <ModifierArguments>    
       <Row>    
          <ModifierId>PAPAL_PRIMACY_PRESSURE_ON_ADOPTION</ModifierId>    
          <Name>Amount</Name>    
          <Value>200</Value>    
       </Row>    
    </ModifierArguments>    
    <BeliefModifiers>    
       <Row BeliefType="BELIEF_PAPAL_PRIMACY">    
          <ModifierId>PAPAL_PRIMACY_PRESSURE_ON_ADOPTION</ModifierId>    
       </Row>    
    </BeliefModifiers>  
</GameInfo>
```

And here is the same thing, implemented as SQL:
```sql
INSERT INTO Modifiers(ModifierId, ModifierType) VALUES
('PAPAL_PRIMACY_PRESSURE_ON_ADOPTION', 'MY_MODIFIER_TYPE');

INSERT INTO ModifierArguments(ModifierId, Name, Value) VALUES
('PAPAL_PRIMACY_PRESSURE_ON_ADOPTION', 'Amount', 200);

INSERT INTO BeliefModifiers(BeliefType, ModifierId) VALUES
('BELIEF_PAPAL_PRIMACY', 'PAPAL_PRIMACY_PRESSURE_ON_ADOPTION');
```
The XML is always within a \<GameInfo\> Tag. Within that, a Tag is opened to specify the table to target with commands, like \<Modifiers\>. Then a command is started, like \<Row\> to add a new entry, and the details of what to include in that command are Tags or Properties of that Tag. As seen in specifying the ModifierId or ModifierType as Tags in the first example, or the BeliefType in the last example. It seems to be an idiosyncrasy why a Property or nested Tag is used, either works.
Here are the corresponding command translations:
- \<Row\>: INSERT INTO. This simply adds a new row to the database.
- \<Update\> UPDATE. This edits an existing entry in the database.
- \<Delete\> DELETE. This deletes an entry in the database.
- \<Replace\> INSERT OR REPLACE. This can be thought of as INSERT, except if the database already has a row with the same primary key, it overwrites that entry.
- \<InsertOrIgnore\> INSERT OR IGNORE. This can be thought of as INSERT, except if the database already has a row with the same primary key, nothing is written.


 Civ VII introduced a new XML format to save time when defining Modifiers and Requirements. This format is an abstraction that handles some of the busy work in setting up a Modifier, and linking entries in tables, here is a simple Modifier.
 
```xml
<?xml version="1.0" encoding="utf-8"?>  
<GameEffects xmlns="GameEffects">  
	<Modifier id="CATHERINE_MOD_CITY_SCIENCE" collection="COLLECTION_PLAYER_CITIES" effect="EFFECT_CITY_ADJUST_YIELD_CONVERSION">  
	    <SubjectRequirements>  
	       <Requirement type="REQUIREMENT_CITY_IS_CITY"/>  
	       <Requirement type="REQUIREMENT_PLOT_BIOME_TYPE_MATCHES">  
	          <Argument name="BiomeType">BIOME_TUNDRA</Argument>  
	       </Requirement>  
	    </SubjectRequirements>  
	    <Argument name="FromYieldType">YIELD_CULTURE</Argument>  
	    <Argument name="ToYieldType">YIELD_SCIENCE</Argument>  
	    <Argument name="Percent">25</Argument>  
	    <Argument name="Tooltip">LOC_TRAIT_LEADER_CATHERINE_ABILITY_NAME</Argument>  
	</Modifier>
</GameEffects>
```
This is then transformed by the game into this SQL, which is quite lengthy! Essentially what it does is take that ModifierId, `CATHERINE_MOD_CITY_SCIENCE`, and make a ModifierType, with the suffix `_TYPE`, and then make Modifier entries using that. If there are any requirements, either Subject or Owner, it makes a RequirementSet, and then populates it with Requirements, using the ModifierId + the suffix `_SUBJECT_REQUIREMENTS` for SubjectRequirements, and then enumerates over the requirements with the addition of `_1`, `_2` and so on, for each requirement. If there is a OwnerRequirements, the suffix is `_OWNER_REQUIREMENTS`:
```sql
INSERT INTO DynamicModifiers(ModifierType, CollectionType, EffectType) VALUES
('CATHERINE_MOD_CITY_SCIENCE_TYPE', 'COLLECTION_PLAYER_CITIES', 'EFFECT_CITY_ADJUST_YIELD_CONVERSION');

INSERT INTO Types(Type, Kind) VALUES
('CATHERINE_MOD_CITY_SCIENCE_TYPE', 'KIND_MODIFIER');

INSERT INTO Modifiers(ModifierId, ModifierType, SubjectRequirementSetId) VALUES
('CATHERINE_MOD_CITY_SCIENCE', 'CATHERINE_MOD_CITY_SCIENCE_TYPE', 'CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS');

INSERT INTO RequirementSets(RequirementSetId) VALUES
('CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS');

INSERT INTO Requirements(RequirementId, RequirementType) VALUES
('CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS_1', 'REQUIREMENT_CITY_IS_CITY'),
('CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS_2', 'REQUIREMENT_PLOT_BIOME_TYPE_MATCHES');

INSERT INTO RequirementArguments(RequirementId, Name, Value) VALUES
('CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS_2', 'BiomeType', 'BIOME_TUNDRA');

INSERT INTO RequirementSetRequirements(RequirementSetId, RequirementId) VALUES
('CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS', 'CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS_1'),
('CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS', 'CATHERINE_MOD_CITY_SCIENCE_SUBJECT_REQUIREMENTS_2');

INSERT INTO ModifierArguments(ModifierId, Name, Value) VALUES
('CATHERINE_MOD_CITY_SCIENCE', 'FromYieldType', 'YIELD_CULTURE'),
('CATHERINE_MOD_CITY_SCIENCE', 'ToYieldType', 'YIELD_SCIENCE'),
('CATHERINE_MOD_CITY_SCIENCE', 'Percent', '25'),
('CATHERINE_MOD_CITY_SCIENCE', 'Tooltip', 'LOC_TRAIT_LEADER_CATHERINE_ABILITY_NAME');
```

I will also give another example that covers another case, where you want entries in ModifierStrings. This is useful for combat previews:
```xml
<Modifier id="TRENCHWORKS_MOD_FORTIFIED_DISTRICT" collection="COLLECTION_PLAYER_COMBAT" effect="EFFECT_ADJUST_UNIT_STRENGTH_MODIFIER">  
        <SubjectRequirements>  
                <Requirement type="REQUIREMENT_DEFENDER_IS_PLAYER_OWNED_DISTRICT"/>  
        </SubjectRequirements>  
        <Argument name="Amount">3</Argument>  
        <String context="Preview">LOC_TRADITION_TRENCHWORKS_PREVIEW</String>  
        <String context="Description">LOC_TRADITION_TRENCHWORKS_DESCRIPTION</String>  
</Modifier>
```

```sql
INSERT INTO DynamicModifiers(ModifierType, CollectionType, EffectType) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT_TYPE', 'COLLECTION_PLAYER_COMBAT', 'EFFECT_ADJUST_UNIT_STRENGTH_MODIFIER');

INSERT INTO Types(Type, Kind) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT_TYPE', 'KIND_MODIFIER');

INSERT INTO Modifiers(ModifierId, ModifierType, SubjectRequirementSetId) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT', 'TRENCHWORKS_MOD_FORTIFIED_DISTRICT_TYPE', 'TRENCHWORKS_MOD_FORTIFIED_DISTRICT_SUBJECT_REQUIREMENTS');
INSERT INTO RequirementSets(RequirementSetId) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT_SUBJECT_REQUIREMENTS');

INSERT INTO Requirements(RequirementId, RequirementType) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT_SUBJECT_REQUIREMENTS_1', 'REQUIREMENT_DEFENDER_IS_PLAYER_OWNED_DISTRICT';

INSERT INTO RequirementSetRequirements(RequirementSetId, RequirementId) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT_SUBJECT_REQUIREMENTS', 'TRENCHWORKS_MOD_FORTIFIED_DISTRICT_SUBJECT_REQUIREMENTS_1');

INSERT INTO ModifierArguments(ModifierId, Name, Value) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT', 'Amount', '3');

INSERT INTO ModifierStrings(ModifierId, Context, Text) VALUES
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT', 'Preview', 'LOC_TRADITION_TRENCHWORKS_PREVIEW'),
('TRENCHWORKS_MOD_FORTIFIED_DISTRICT', 'Description', 'LOC_TRADITION_TRENCHWORKS_DESCRIPTION');
```

ModifierStrings are used for combat previews and tooltips.

You can also define RequirementSets or even Requirements here, though its less common. These are a real time saver though:
```xml
<?xml version="1.0" encoding="utf-8"?>  
<GameEffects xmlns="GameEffects">  
	<RequirementSet id="REQSET_DISCOVERY_23003E_NARRATIVE">  
	    <Requirement type="REQUIREMENT_GAME_TURN_IS_X_NARRATIVE">  
	        <Argument name="AfterTurn">2</Argument>  
	    </Requirement>  
	</RequirementSet>
</GameEffects>
```
Is equivalent to:
```sql
INSERT INTO RequirementSets(RequirementSetId) VALUES
('REQSET_DISCOVERY_23003E_NARRATIVE');
INSERT INTO Requirements(RequirementId, RequirementType) VALUES
('REQSET_DISCOVERY_23003E_NARRATIVE_SUBJECT_REQUIREMENTS_1', 'REQUIREMENT_GAME_TURN_IS_X_NARRATIVE');

INSERT INTO RequirementArguments(RequirementId, Name, Value) VALUES
('REQSET_DISCOVERY_23003E_NARRATIVE_SUBJECT_REQUIREMENTS_1', 'AfterTurn', '2');

INSERT INTO RequirementSetRequirements(RequirementSetId, RequirementId) VALUES
('REQSET_DISCOVERY_23003E_NARRATIVE', 'REQSET_DISCOVERY_23003E_NARRATIVE_SUBJECT_REQUIREMENTS_1');
```

You can also make a simple requirement, like this:
```xml
<Requirement id="REQ_STORY_CIVILIZATION_AKSUM" type="REQUIREMENT_PLAYER_CIVILIZATION_TYPE_MATCHES">  
       <Argument name="CivilizationType">CIVILIZATION_AKSUM</Argument>  
   </Requirement>
```

The GameEffects XML has some idiosyncrasies that are worth pointing out. certain tags don't exactly map to the columns they use, as a rule, they separate words in xml tags using a `-`, so the Modifiers table column `RunOnce` becomes `run-once`.
- run-once -> RunOnce
- subject-stack-limit -> SubjectStackLimit
- owner-stack-limit -> OwnerStackLimit
If you need special arguments in the RequirementArguments table or ModifierArguments table, you can do it inside the tag:
```xml
<Modifier id="1092A_NARRATIVE_MODIFIER" collection="COLLECTION_PLAYER_CITIES" effect="EFFECT_CITY_ADJUST_CONSTRUCTIBLE_YIELD" run-once="false" permanent="true">  
    <Argument name="YieldType">YIELD_PRODUCTION</Argument>  
    <Argument name="Amount" type="ScaleByGameAge" extra="100">1</Argument>  
    <Argument name="ConstructibleType">BUILDING_ALTAR</Argument>  
</Modifier>
```

```xml
<Requirement inverse="true" type="REQUIREMENT_PLAYER_HAS_COMPLETED_PROGRESSION_TREE_NODE">  
    <Argument name="ProgressionTreeNodeType">NODE_TECH_MO_INDUSTRIALIZATION</Argument>  
    <Argument name="MinDepth">1</Argument>  
</Requirement>
```

RequirementSets without a type default to `REQUIREMENTSET_TEST_ALL`, meaning all the requirements listed must be met, you can change this to ANY if you like with this:
```xml
<SubjectRequirements type="REQUIREMENTSET_TEST_ANY">  
   <Requirement type="REQUIREMENT_PLOT_IS_OWNER"/>  
   <Requirement type="REQUIREMENT_PLOT_IS_SUZERAIN_BY_OWNER"/>  
</SubjectRequirements>  
```

One note is that firaxises parser is VERY permissive, and will not warn you when you make mistakes in XML. Take this example of a bug that has existed in the game for over 6 months:

```xml
<Modifier id="MEMENTO_LAKSHMIBAI_DHAL_MODIFIER_2" collection="COLLECTION_UNIT_COMBAT" effect="EFFECT_ADJUST_UNIT_STRENGTH_MODIFIER">  
    <SubjectRequirements>  
       <Requirement type="REQUIREMENT_PLAYER_IS_ATTACKING">  
          <Argument name="Inverse">true</Argument>  
       </Requirement>  
    </SubjectRequirements>  
    <SubjectRequirements type="REQUIREMENTSET_TEST_ANY">  
       <Requirement type="REQUIREMENT_PLOT_IS_OWNER"/>  
       <Requirement type="REQUIREMENT_PLOT_IS_SUZERAIN_BY_OWNER"/>  
    </SubjectRequirements>  
    <Argument name="Amount">2</Argument>  
    <String context="Preview">LOC_MEMENTO_LAKSHMIBAI_DHAL_COMBAT_PREVIEW</String>  
</Modifier>
```
It defines a SubjectRequirements tag twice, and what happens is that the second SubjectRequirements is never assigned, and thus this memento always applies a +2 on defense, whether in friendly territory or not. I could infer why they did this, they want the first requirement, REQUIREMENT_PLAYER_IS_ATTACKING to always be checked, and the second and third requirements to be if either of those are true. 