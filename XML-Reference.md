# XML Reference

This page documents all XML elements, attributes, and tags used in Civilization VII modding. Information sourced from official Firaxis documentation and verified against game source files.

## XML File Types

Civ VII uses several XML file types with different root elements:

| Root Element | Purpose | File Extension |
|--------------|---------|----------------|
| `<Database>` | Standard database modifications | `.xml` |
| `<GameEffects>` | Simplified modifier definitions | `.xml` |
| `<Mod>` | Mod configuration | `.modinfo` |

---

## ModInfo XML Schema

The `.modinfo` file is the entry point for all mods.

### Root Element: `<Mod>`

```xml
<?xml version="1.0" encoding="utf-8"?>
<Mod id="my-mod-id" version="1" xmlns="ModInfo">
```

| Attribute | Required | Description |
|-----------|----------|-------------|
| `id` | Yes | Unique identifier. Use lowercase, dashes, ASCII only. Max 64 chars. Prefix with developer tag (e.g., `fxs-`, `suk-`) |
| `version` | Yes | Version number |
| `xmlns` | Yes | Must be `ModInfo` |

### `<Properties>`

```xml
<Properties>
    <Name>My Mod Name</Name>
    <Description>What the mod does</Description>
    <Authors>Your Name</Authors>
    <AffectsSavedGames>1</AffectsSavedGames>
    <Package>optional-package-name</Package>
    <PackageSortIndex>0</PackageSortIndex>
    <ShowInBrowser>1</ShowInBrowser>
    <EnabledByDefault>1</EnabledByDefault>
</Properties>
```

| Element | Required | Description | Default |
|---------|----------|-------------|---------|
| `Name` | Yes | Display name in Add-Ons screen | - |
| `Description` | Yes | Description text | - |
| `Authors` | Yes | Author name(s) | - |
| `AffectsSavedGames` | No | `1` = can't add/remove mid-game, `0` = UI/text only | `1` |
| `Package` | No | Groups mods together (not currently used) | - |
| `PackageSortIndex` | No | Sort order within package | - |
| `ShowInBrowser` | No | Show in Add-Ons screen | `1` |
| `EnabledByDefault` | No | Auto-enable on first install | `1` |

### `<Dependencies>`

```xml
<Dependencies>
    <Mod id="other-mod-id" title="Other Mod Name"/>
</Dependencies>
```

Dependencies must be active for this mod to activate. They load before this mod.

| Attribute | Description |
|-----------|-------------|
| `id` | Mod ID of dependency |
| `title` | Display name of dependency |

**Default dependencies** (always loaded): `core`, `base-standard`, `age-antiquity`, `age-exploration`, `age-modern`

### `<References>`

```xml
<References>
    <Mod id="other-mod-id" title="Other Mod Name"/>
</References>
```

References load before this mod but don't require activation.

### `<ActionCriteria>`

Defines conditions for when ActionGroups execute.

```xml
<ActionCriteria>
    <Criteria id="my-criteria">
        <AgeInUse>AGE_ANTIQUITY</AgeInUse>
    </Criteria>
</ActionCriteria>
```

| Attribute | Description |
|-----------|-------------|
| `id` | Unique identifier (per mod) |
| `any` | If `true`, ANY condition matches. If absent/false, ALL must match |

#### Criterion Types

| Element | Description | Example |
|---------|-------------|---------|
| `<AlwaysMet>` | Always true | `<AlwaysMet></AlwaysMet>` |
| `<NeverMet>` | Always false | `<NeverMet></NeverMet>` |
| `<AgeInUse>` | Current age matches | `<AgeInUse>AGE_ANTIQUITY</AgeInUse>` |
| `<AgeWasUsed>` | Previous age matches (not current) | `<AgeWasUsed>AGE_ANTIQUITY</AgeWasUsed>` |
| `<AgeEverInUse>` | Current or previous age matches | `<AgeEverInUse>AGE_ANTIQUITY</AgeEverInUse>` |
| `<ModInUse>` | Mod is active | `<ModInUse>other-mod-id</ModInUse>` |
| `<MapInUse>` | Map type matches | `<MapInUse>{base-standard}maps/continents.js</MapInUse>` |
| `<RuleSetInUse>` | Ruleset matches | `<RuleSetInUse>RULESET_STANDARD</RuleSetInUse>` |
| `<GameModeInUse>` | Game mode matches | `<GameModeInUse>SinglePlayer</GameModeInUse>` |
| `<LeaderPlayable>` | Leader is selectable | `<LeaderPlayable>LEADER_HATSHEPSUT</LeaderPlayable>` |
| `<CivilizationPlayable>` | Civ is selectable (age-aware) | `<CivilizationPlayable>CIVILIZATION_ROME</CivilizationPlayable>` |
| `<ConfigurationValueMatches>` | Game config matches | See below |
| `<ConfigurationValueContains>` | Config in list | See below |

**Inverse modifier:** Add `inverse="1"` to negate any criterion.

```xml
<AgeInUse inverse="1">AGE_ANTIQUITY</AgeInUse>  <!-- NOT Antiquity -->
```

**ModInUse with version:**
```xml
<ModInUse>
    <Version>2.0</Version>
    <Value>other-mod-id</Value>
</ModInUse>
```

**ConfigurationValueMatches:**
```xml
<ConfigurationValueMatches>
    <Group>Game</Group>
    <ConfigurationId>SpeedType</ConfigurationId>
    <Value>GAMESPEED_STANDARD</Value>
</ConfigurationValueMatches>
```

**ConfigurationValueContains:**
```xml
<ConfigurationValueContains>
    <Group>Game</Group>
    <ConfigurationId>Handicap</ConfigurationId>
    <Value>DIFFICULTY_PRINCE,DIFFICULTY_KING</Value>
</ConfigurationValueContains>
```

**GameModeInUse values:** `WorldBuilder`, `SinglePlayer`, `HotSeat`, `MultiPlayer`

### `<ActionGroups>`

```xml
<ActionGroups>
    <ActionGroup id="my-actions" scope="game" criteria="my-criteria">
        <Properties>
            <LoadOrder>10</LoadOrder>
        </Properties>
        <Actions>
            <!-- Action elements here -->
        </Actions>
    </ActionGroup>
</ActionGroups>
```

| Attribute | Description |
|-----------|-------------|
| `id` | Unique identifier (per mod) |
| `scope` | `game` (gameplay) or `shell` (frontend/menus) |
| `criteria` | References a Criteria id |

#### Action Types

| Action | Description | Scope |
|--------|-------------|-------|
| `<UpdateDatabase>` | Load `.xml`/`.sql` into game/shell database | Both |
| `<UpdateText>` | Load localization data | Both |
| `<UpdateIcons>` | Load icon definitions | Both |
| `<UpdateColors>` | Load color definitions | Both |
| `<UpdateArt>` | Load art assets | Both |
| `<ImportFiles>` | Import files (images, scripts) | Both |
| `<UIScripts>` | Load UI JavaScript files | Both |
| `<UIShortcuts>` | Load debug panel HTML | Both |
| `<UpdateVisualRemaps>` | Remap visual assets | Both |
| `<MapGenScripts>` | Load map generation scripts | Game |
| `<ScenarioScripts>` | Load gameplay scripts | Game |

Each action contains `<Item>` elements with file paths:

```xml
<Actions>
    <UpdateDatabase>
        <Item>data/my-data.xml</Item>
        <Item>data/more-data.sql</Item>
    </UpdateDatabase>
    <UpdateText>
        <Item>text/my-text.xml</Item>
    </UpdateText>
    <ImportFiles>
        <Item>icons/my-icon.png</Item>
    </ImportFiles>
</Actions>
```

---

## Database XML Schema

### Root Element: `<Database>`

Standard database modifications use `<Database>` as root:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Database>
    <!-- Table elements here -->
</Database>
```

### Table Elements

Each table is an element containing `<Row>` children:

```xml
<TableName>
    <Row Column1="value1" Column2="value2"/>
    <Row Column1="value3" Column2="value4"/>
</TableName>
```

### Core Tables

#### Types
Every game entity must be registered:

```xml
<Types>
    <Row Type="UNIT_MY_UNIT" Kind="KIND_UNIT"/>
    <Row Type="BUILDING_MY_BUILDING" Kind="KIND_BUILDING"/>
    <Row Type="CIVILIZATION_MY_CIV" Kind="KIND_CIVILIZATION"/>
</Types>
```

| Column | Type | Description |
|--------|------|-------------|
| `Type` | TEXT | Unique identifier (e.g., `UNIT_WARRIOR`) |
| `Kind` | TEXT | Entity kind (e.g., `KIND_UNIT`) |

**Common Kinds:** `KIND_UNIT`, `KIND_BUILDING`, `KIND_CIVILIZATION`, `KIND_LEADER`, `KIND_TRAIT`, `KIND_TRADITION`, `KIND_MODIFIER`, `KIND_ABILITY`, `KIND_RESOURCE`, `KIND_NARRATIVE_STORY`

#### Units

```xml
<Units>
    <Row
        UnitType="UNIT_WARRIOR"
        Name="LOC_UNIT_WARRIOR_NAME"
        Description="LOC_UNIT_WARRIOR_DESCRIPTION"
        BaseSightRange="2"
        BaseMoves="2"
        UnitMovementClass="UNIT_MOVEMENT_CLASS_FOOT"
        Domain="DOMAIN_LAND"
        CoreClass="CORE_CLASS_MILITARY"
        FormationClass="FORMATION_CLASS_LAND_COMBAT"
        ZoneOfControl="true"
        CanTrain="true"
    />
</Units>
```

| Column | Type | Description |
|--------|------|-------------|
| `UnitType` | TEXT | Primary key, matches Type |
| `Name` | TEXT | Localization key |
| `Description` | TEXT | Localization key |
| `BaseSightRange` | INTEGER | Vision range |
| `BaseMoves` | INTEGER | Movement points |
| `UnitMovementClass` | TEXT | Movement type |
| `Domain` | TEXT | `DOMAIN_LAND`, `DOMAIN_SEA`, `DOMAIN_AIR` |
| `CoreClass` | TEXT | `CORE_CLASS_MILITARY`, `CORE_CLASS_CIVILIAN`, etc. |
| `FormationClass` | TEXT | Formation type |
| `ZoneOfControl` | BOOLEAN | Exerts ZOC |
| `CanTrain` | BOOLEAN | Can be trained |
| `CanPurchase` | BOOLEAN | Can be purchased |
| `CanEarnExperience` | BOOLEAN | Gains XP |

#### Unit_Stats

```xml
<Unit_Stats>
    <Row UnitType="UNIT_WARRIOR" Combat="25"/>
    <Row UnitType="UNIT_ARCHER" Combat="15" RangedCombat="25" Range="2"/>
</Unit_Stats>
```

#### TypeTags

```xml
<TypeTags>
    <Row Type="UNIT_WARRIOR" Tag="UNIT_CLASS_COMBAT"/>
    <Row Type="UNIT_WARRIOR" Tag="UNIT_CLASS_MELEE"/>
    <Row Type="UNIT_WARRIOR" Tag="UNIT_CLASS_INFANTRY"/>
</TypeTags>
```

#### Civilizations

```xml
<Civilizations>
    <Row
        CivilizationType="CIVILIZATION_ROME"
        Name="LOC_CIVILIZATION_ROME_NAME"
        FullName="LOC_CIVILIZATION_ROME_FULLNAME"
        Description="LOC_CIVILIZATION_ROME_DESCRIPTION"
        Adjective="LOC_CIVILIZATION_ROME_ADJECTIVE"
        StartingCivilizationLevelType="CIVILIZATION_LEVEL_FULL_CIV"
        CapitalName="LOC_CITY_NAME_ROME_CAPITAL"
        RandomCityNameDepth="15"
    />
</Civilizations>
```

#### Traits

```xml
<Traits>
    <Row
        TraitType="TRAIT_CIV_ABILITY"
        Name="LOC_TRAIT_NAME"
        Description="LOC_TRAIT_DESCRIPTION"
        InternalOnly="false"
    />
</Traits>
```

#### CivilizationTraits

```xml
<CivilizationTraits>
    <Row CivilizationType="CIVILIZATION_ROME" TraitType="TRAIT_ANTIQUITY_CIV"/>
    <Row CivilizationType="CIVILIZATION_ROME" TraitType="TRAIT_ROME_ABILITY"/>
</CivilizationTraits>
```

#### Leaders

```xml
<Leaders>
    <Row
        LeaderType="LEADER_CAESAR"
        Name="LOC_LEADER_CAESAR_NAME"
        InheritFrom="LEADER_DEFAULT"
    />
</Leaders>
```

#### Traditions (Policies)

```xml
<Traditions>
    <Row
        TraditionType="TRADITION_MY_POLICY"
        Name="LOC_TRADITION_NAME"
        Description="LOC_TRADITION_DESCRIPTION"
    />
</Traditions>
```

#### ProgressionTreeNodeUnlocks

```xml
<ProgressionTreeNodeUnlocks>
    <Row
        ProgressionTreeNodeType="NODE_TECH_AQ_BRONZE_WORKING"
        TargetKind="KIND_UNIT"
        TargetType="UNIT_WARRIOR"
        UnlockDepth="1"
    />
</ProgressionTreeNodeUnlocks>
```

### Modifier Tables (Database Method)

When not using GameEffects XML:

#### DynamicModifiers

```xml
<DynamicModifiers>
    <Row
        ModifierType="MY_MODIFIER_TYPE"
        CollectionType="COLLECTION_PLAYER_CITIES"
        EffectType="EFFECT_CITY_ADJUST_YIELD"
    />
</DynamicModifiers>
```

#### Modifiers

```xml
<Modifiers>
    <Row
        ModifierId="MY_MODIFIER"
        ModifierType="MY_MODIFIER_TYPE"
        OwnerRequirementSetID="REQSET_OWNER"
        SubjectRequirementSetID="REQSET_SUBJECT"
    />
</Modifiers>
```

#### ModifierArguments

```xml
<ModifierArguments>
    <Row ModifierId="MY_MODIFIER" Name="YieldType" Value="YIELD_FOOD"/>
    <Row ModifierId="MY_MODIFIER" Name="Amount" Value="2"/>
</ModifierArguments>
```

#### RequirementSets

```xml
<RequirementSets>
    <Row
        RequirementSetId="REQSET_MY_REQUIREMENTS"
        RequirementSetType="REQUIREMENTSET_TEST_ALL"
    />
</RequirementSets>
```

| RequirementSetType | Description |
|--------------------|-------------|
| `REQUIREMENTSET_TEST_ALL` | ALL requirements must be met |
| `REQUIREMENTSET_TEST_ANY` | ANY requirement must be met |

#### Requirements

```xml
<Requirements>
    <Row
        RequirementId="REQ_HAS_GRANARY"
        RequirementType="REQUIREMENT_CITY_HAS_BUILDING"
    />
</Requirements>
```

#### RequirementSetRequirements

```xml
<RequirementSetRequirements>
    <Row RequirementSetId="REQSET_MY_REQUIREMENTS" RequirementId="REQ_HAS_GRANARY"/>
</RequirementSetRequirements>
```

#### RequirementArguments

```xml
<RequirementArguments>
    <Row RequirementId="REQ_HAS_GRANARY" Name="BuildingType" Value="BUILDING_GRANARY"/>
</RequirementArguments>
```

### EntityModifier Tables

Link modifiers to game entities:

| Table | Links To |
|-------|----------|
| `TraitModifiers` | Civilization/Leader traits |
| `TraditionModifiers` | Traditions and policies |
| `UnitAbilityModifiers` | Unit abilities |
| `ConstructibleModifiers` | Buildings and wonders |
| `GameModifiers` | Global game modifiers |

```xml
<TraitModifiers>
    <Row TraitType="TRAIT_CIV_ABILITY" ModifierId="MY_MODIFIER"/>
</TraitModifiers>

<TraditionModifiers>
    <Row TraditionType="TRADITION_MY_POLICY" ModifierId="MY_MODIFIER"/>
</TraditionModifiers>
```

---

## GameEffects XML Schema

Simplified modifier creation. Cannot mix with standard Database operations in same file.

### Root Element: `<GameEffects>`

```xml
<?xml version="1.0" encoding="utf-8"?>
<GameEffects xmlns="GameEffects">
    <!-- Modifier elements here -->
</GameEffects>
```

### `<Modifier>` Element

```xml
<Modifier id="MY_MODIFIER" collection="COLLECTION_PLAYER_CITIES" effect="EFFECT_CITY_ADJUST_YIELD" permanent="true">
    <Argument name="YieldType">YIELD_FOOD</Argument>
    <Argument name="Amount">2</Argument>
    <String context="Description">LOC_MY_MODIFIER_DESCRIPTION</String>
</Modifier>
```

| Attribute | Required | Description |
|-----------|----------|-------------|
| `id` | Yes | Unique modifier ID |
| `collection` | Yes | Collection type (subjects) |
| `effect` | Yes | Effect type (what it does) |
| `permanent` | No | `true` for persistent effects (narrative events) |

### `<Argument>` Element

```xml
<Argument name="ArgumentName">ArgumentValue</Argument>
```

Arguments vary by effect type. Common examples:

| Argument | Used With | Description |
|----------|-----------|-------------|
| `YieldType` | Yield effects | `YIELD_FOOD`, `YIELD_PRODUCTION`, etc. |
| `Amount` | Most effects | Numeric value |
| `BuildingType` | Building effects | Building type |
| `ConstructibleType` | Constructible effects | Building/wonder type |
| `UnitTag` | Unit effects | Unit class tag |

### `<String>` Element

```xml
<String context="Description">LOC_MY_TEXT</String>
<String context="Preview">LOC_COMBAT_PREVIEW</String>
```

### Requirements in GameEffects

```xml
<Modifier id="MY_MODIFIER" collection="COLLECTION_PLAYER_CITIES" effect="EFFECT_CITY_ADJUST_YIELD">
    <OwnerRequirements type="REQUIREMENTSET_TEST_ALL">
        <Requirement type="REQUIREMENT_PLAYER_HAS_TECHNOLOGY">
            <Argument name="TechnologyType">TECH_WRITING</Argument>
        </Requirement>
    </OwnerRequirements>
    <SubjectRequirements type="REQUIREMENTSET_TEST_ANY">
        <Requirement type="REQUIREMENT_CITY_HAS_BUILDING">
            <Argument name="BuildingType">BUILDING_GRANARY</Argument>
        </Requirement>
        <Requirement type="REQUIREMENT_CITY_HAS_BUILDING">
            <Argument name="BuildingType">BUILDING_WAREHOUSE</Argument>
        </Requirement>
    </SubjectRequirements>
    <Argument name="YieldType">YIELD_FOOD</Argument>
    <Argument name="Amount">2</Argument>
</Modifier>
```

### `<RequirementSet>` (Standalone)

For Narrative Events and reusable requirement sets:

```xml
<RequirementSet id="REQSET_MY_REQUIREMENTS" type="REQUIREMENTSET_TEST_ALL">
    <Requirement type="REQUIREMENT_PLAYER_CIVILIZATION_TYPE_MATCHES">
        <Argument name="CivilizationType">CIVILIZATION_ROME</Argument>
    </Requirement>
</RequirementSet>
```

---

## Localization XML

### LocalizedText Table

```xml
<?xml version="1.0" encoding="utf-8"?>
<Database>
    <LocalizedText>
        <Row Tag="LOC_MY_TEXT" Language="en_US">
            <Text>My localized text here</Text>
        </Row>
    </LocalizedText>
</Database>
```

| Column | Description |
|--------|-------------|
| `Tag` | Unique localization key |
| `Language` | Language code (e.g., `en_US`, `es_ES`, `zh_Hans_CN`) |
| `Text` | The actual text |

### EnglishText Shorthand

```xml
<EnglishText>
    <Row Tag="LOC_MY_TEXT">
        <Text>English text here</Text>
    </Row>
</EnglishText>
```

Equivalent to `LocalizedText` with `Language="en_US"`.

### Inline Icons

Use in localized text:

| Icon Code | Displays |
|-----------|----------|
| `[icon:YIELD_FOOD]` | Food icon |
| `[icon:YIELD_PRODUCTION]` | Production icon |
| `[icon:YIELD_GOLD]` | Gold icon |
| `[icon:YIELD_SCIENCE]` | Science icon |
| `[icon:YIELD_CULTURE]` | Culture icon |
| `[icon:YIELD_HAPPINESS]` | Happiness icon |
| `[icon:YIELD_INFLUENCE]` | Influence icon |
| `[icon:STAT_COMBAT]` | Combat Strength icon |
| `[icon:STAT_MOVEMENT]` | Movement icon |

---

## Icon XML

### IconDefinitions

```xml
<Database>
    <IconDefinitions>
        <Row>
            <ID>BUILDING_MY_BUILDING</ID>
            <Path>fs://game/my-mod-id/icons/my_icon.png</Path>
        </Row>
    </IconDefinitions>
</Database>
```

Icon path format: `fs://game/{mod-id}/{path-in-mod}`

### IconTextureAtlases

```xml
<IconTextureAtlases>
    <Row Name="ICON_ATLAS_MY_ICONS" IconSize="50" Filename="icons/my_icons_50.dds"/>
    <Row Name="ICON_ATLAS_MY_ICONS" IconSize="38" Filename="icons/my_icons_38.dds"/>
</IconTextureAtlases>
```

---

## Color XML

### Colors

```xml
<Database>
    <Colors>
        <Row>
            <Type>COLOR_MY_COLOR</Type>
            <Color>229,117,116,255</Color>
            <Color3D>229,117,116,255</Color3D>
        </Row>
    </Colors>
</Database>
```

- `Color`: RGBA for UI
- `Color3D`: RGBA for 3D models

### PlayerColors

```xml
<PlayerColors>
    <Row>
        <Type>LEADER_MY_LEADER</Type>
        <Usage>Unique</Usage>
        <PrimaryColor>COLOR_MY_PRIMARY</PrimaryColor>
        <SecondaryColor>COLOR_MY_SECONDARY</SecondaryColor>
        <Alt1PrimaryColor>COLOR_ALT1_PRIMARY</Alt1PrimaryColor>
        <Alt1SecondaryColor>COLOR_ALT1_SECONDARY</Alt1SecondaryColor>
    </Row>
</PlayerColors>
```

---

## Narrative Events XML

### NarrativeStories

```xml
<NarrativeStories>
    <Row
        NarrativeStoryType="EVENT_MY_EVENT"
        Name="LOC_EVENT_NAME"
        Description="LOC_EVENT_DESCRIPTION"
        Completion="LOC_EVENT_COMPLETION"
        StoryTitle="LOC_EVENT_TITLE"
        Age="AGE_ANTIQUITY"
        Activation="REQUISITE"
        ActivationRequirementSetId="REQSET_ACTIVATION"
        RequirementSetId="REQSET_COMPLETION"
        UIActivation="STANDARD"
        IsQuest="FALSE"
        Hidden="FALSE"
    />
</NarrativeStories>
```

| Column | Description |
|--------|-------------|
| `NarrativeStoryType` | Primary key |
| `Name` | Button text (required even if unused) |
| `Description` | Tooltip text (required even if unused) |
| `Completion` | Popup body text |
| `StoryTitle` | Popup title |
| `Age` | Which age(s) |
| `Activation` | `REQUISITE`, `LINKED`, `LINKED_REQUISITE`, `AUTO` |
| `ActivationRequirementSetId` | One-time check on init |
| `RequirementSetId` | Completion check (or `Met`) |
| `UIActivation` | `STANDARD`, `DISCOVERY` |
| `IsQuest` | `TRUE`/`FALSE` |
| `Hidden` | Skip popup if `TRUE` |

### NarrativeStory_Links

```xml
<NarrativeStory_Links>
    <Row
        FromNarrativeStoryType="EVENT_PARENT"
        ToNarrativeStoryType="EVENT_CHILD"
        Name="LOC_BUTTON_NAME"
        Description="LOC_BUTTON_DESC"
    />
</NarrativeStory_Links>
```

### NarrativeRewards

```xml
<NarrativeRewards>
    <Row NarrativeRewardType="REWARD_MY_REWARD" ModifierID="MY_MODIFIER"/>
</NarrativeRewards>

<NarrativeStory_Rewards>
    <Row
        NarrativeStoryType="EVENT_MY_EVENT"
        NarrativeRewardType="REWARD_MY_REWARD"
        Activation="COMPLETE"
    />
</NarrativeStory_Rewards>
```

### NarrativeRewardIcons

```xml
<NarrativeRewardIcons>
    <Row NarrativeStoryType="EVENT_MY_EVENT" RewardIconType="YIELD_FOOD"/>
    <Row NarrativeStoryType="EVENT_MY_EVENT" RewardIconType="QUEST"/>
</NarrativeRewardIcons>
```

---

## Common Collection Types

| Collection | Targets |
|------------|---------|
| `COLLECTION_OWNER` | The owner entity |
| `COLLECTION_PLAYER_CITIES` | All player's cities |
| `COLLECTION_PLAYER_UNITS` | All player's units |
| `COLLECTION_PLAYER_TRADE_ROUTES` | Player's trade routes |
| `COLLECTION_CITY_PLOTS` | Plots in a city |
| `COLLECTION_UNIT_COMBAT` | During combat |

## Common Effect Types

| Effect | Description |
|--------|-------------|
| `EFFECT_CITY_ADJUST_YIELD` | Modify city yields |
| `EFFECT_PLOT_ADJUST_YIELD` | Modify plot yields |
| `EFFECT_ADJUST_UNIT_COMBAT_STRENGTH` | Modify combat strength |
| `EFFECT_PLAYER_ADJUST_CONSTRUCTIBLE_YIELD` | Modify building yields |
| `EFFECT_TRADE_ROUTE_ADJUST_YIELD` | Modify trade route yields |
| `EFFECT_CITY_ADJUST_UNIT_TAG_ERA_PRODUCTION` | Production bonus for unit types |

## All Requirement Types

Requirements check game state conditions. Use in `<Requirement type="...">` elements.

### How Requirements Work

Requirements combine into **RequirementSets**:
- `REQUIREMENTSET_TEST_ALL` - ALL must pass (AND logic)
- `REQUIREMENTSET_TEST_ANY` - ANY can pass (OR logic)

Add `Inverse="true"` to negate any requirement.

---

### City Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_CITY_HAS_BUILDING` | City has specific building | `BuildingType` |
| `REQUIREMENT_CITY_HAS_BUILD_QUEUE` | City is full city (not town) | - |
| `REQUIREMENT_CITY_IS_CITY` | Settlement is city | - |
| `REQUIREMENT_CITY_FOLLOWS_RELIGION` | City follows religion | `ReligionType` |
| `REQUIREMENT_CITY_FOUNDED_WITH_X_BIOME_TILES` | Biome tiles at founding | `BiomeType`, `Amount` |

**Example:**
```xml
<Requirement type="REQUIREMENT_CITY_HAS_BUILDING">
    <Argument name="BuildingType">BUILDING_GRANARY</Argument>
</Requirement>
```

---

### Plot Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_PLOT_TERRAIN_TYPE_MATCHES` | Terrain type check | `TerrainType` |
| `REQUIREMENT_PLOT_BIOME_TYPE_MATCHES` | Biome type check | `BiomeType` |
| `REQUIREMENT_PLOT_FEATURE_TYPE_MATCHES` | Feature check | `FeatureType` |
| `REQUIREMENT_PLOT_DISTRICT_CLASS` | District class | `DistrictClass` (can be comma-separated) |
| `REQUIREMENT_PLOT_HAS_CONSTRUCTIBLE` | Has building/improvement | `ConstructibleType` |
| `REQUIREMENT_PLOT_ADJACENT_CONSTRUCTIBLE_TAG` | Adjacent to tagged building | `Tag` |
| `REQUIREMENT_PLOT_IS_RIVER` | On river | `Navigable` (optional) |
| `REQUIREMENT_PLOT_IS_LAKE` | Is lake tile | - |
| `REQUIREMENT_PLOT_ADJACENT_TO_COAST` | Adjacent to coast | - |
| `REQUIREMENT_PLOT_ADJACENT_TO_LAKE` | Adjacent to lake | - |
| `REQUIREMENT_PLOT_ADJACENT_TO_RIVER` | Adjacent to river | `Navigable` (optional) |
| `REQUIREMENT_PLOT_RESOURCE_VISIBLE` | Has visible resource | - |
| `REQUIREMENT_PLOT_IS_HOMELANDS` | In player homelands | - |
| `REQUIREMENT_PLOT_ADJACENT_TO_OWNER` | Adjacent to owned territory | - |

**Terrain Types:** `TERRAIN_GRASS`, `TERRAIN_PLAINS`, `TERRAIN_DESERT`, `TERRAIN_TUNDRA`, `TERRAIN_SNOW`, `TERRAIN_COAST`, `TERRAIN_OCEAN`, `TERRAIN_HILL`, `TERRAIN_MOUNTAIN`

**Biome Types:** `BIOME_GRASSLANDS`, `BIOME_PLAINS`, `BIOME_DESERT`, `BIOME_TUNDRA`, `BIOME_TROPICAL`, `BIOME_MARINE`

**Feature Types:** `FEATURE_FOREST`, `FEATURE_JUNGLE`, `FEATURE_MARSH`, `FEATURE_OASIS`, `FEATURE_FLOODPLAINS`, `FEATURE_REEF`, `FEATURE_NAVIGABLE_RIVER`, `FEATURE_MOUNTAIN_PASSABLE`

**District Classes:** `CITYCENTER`, `URBAN`, `RURAL`, `WONDER`

**Example:**
```xml
<Requirement type="REQUIREMENT_PLOT_TERRAIN_TYPE_MATCHES">
    <Argument name="TerrainType">TERRAIN_HILL</Argument>
</Requirement>
```

---

### Unit Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_UNIT_TAG_MATCHES` | Unit has tag | `Tag` |
| `REQUIREMENT_OPPONENT_UNIT_TAG_MATCHES` | Enemy unit has tag (combat) | `Tag` |
| `REQUIREMENT_UNIT_DOMAIN_MATCHES` | Unit domain | `UnitDomain` |
| `REQUIREMENT_UNIT_TYPE_MATCHES` | Specific unit type | `UnitType` |
| `REQUIREMENT_UNIT_CLASS_MATCHES` | Unit class | `UnitClass` |

**Unit Tags:** `UNIT_CLASS_COMBAT`, `UNIT_CLASS_NON_COMBAT`, `UNIT_CLASS_MELEE`, `UNIT_CLASS_RANGED`, `UNIT_CLASS_SIEGE`, `UNIT_CLASS_INFANTRY`, `UNIT_CLASS_CAVALRY`, `UNIT_CLASS_MOUNTED`, `UNIT_CLASS_NAVAL`, `UNIT_CLASS_AIRCRAFT`, `UNIT_CLASS_HEAVY`, `UNIT_CLASS_LIGHT`, `UNIT_CLASS_COMMAND`

**Domains:** `DOMAIN_LAND`, `DOMAIN_SEA`, `DOMAIN_AIR`

**Example:**
```xml
<Requirement type="REQUIREMENT_UNIT_TAG_MATCHES">
    <Argument name="Tag">UNIT_CLASS_INFANTRY</Argument>
</Requirement>
```

---

### Player Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_PLAYER_IS_HUMAN` | Player is human | - |
| `REQUIREMENT_PLAYER_IS_MAJOR` | Major civilization | - |
| `REQUIREMENT_PLAYER_IS_MINOR` | City-state/minor civ | - |
| `REQUIREMENT_PLAYER_IS_ATTACKING` | Is attacker (combat) | - |
| `REQUIREMENT_PLAYER_CIVILIZATION_TYPE_MATCHES` | Specific civ | `CivilizationType` |
| `REQUIREMENT_PLAYER_LEADER_TYPE_MATCHES` | Specific leader | `LeaderType` |
| `REQUIREMENT_PLAYER_HAS_CIVILIZATION_OR_LEADER_TRAIT` | Has trait | `TraitType` |
| `REQUIREMENT_PLAYER_HAS_COMPLETED_PROGRESSION_TREE_NODE` | Has tech/civic | `ProgressionTreeNodeType`, `MinDepth` |
| `REQUIREMENT_PLAYER_HAS_UNLOCK` | Has unlock | `UnlockType` |
| `REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_BUILDINGS` | Building count | `BuildingType`, `Amount` |
| `REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_UNIT_TYPE` | Unit count | `UnitTag`, `Amount` |
| `REQUIREMENT_PLAYER_HAS_FOUNDED_X_CITIES` | City count | `Amount` |
| `REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_CITIES_WITH_CONSTRUCTIBLE` | Cities with building | `ConstructibleType`, `Amount` |
| `REQUIREMENT_PLAYER_HAS_X_SETTLEMENTS_AT` | Settlements at location | `LocationType`, `Amount` |
| `REQUIREMENT_PLAYER_HAS_X_SETTLEMENTS_IN_BIOME` | Settlements in biome | `BiomeType`, `Amount` |
| `REQUIREMENT_PLAYER_HAS_X_WONDERS` | Wonder count | `Amount` |
| `REQUIREMENT_PLAYER_HAS_X_RESOURCES_IN_ONE_CITY` | Resources in city | `Amount` |
| `REQUIREMENT_PLAYER_TOTAL_IMPROVED_RESOURCES` | Improved resources | `ResourceType`, `Amount` |
| `REQUIREMENT_PLAYER_CONQUERED_X_CITIES` | Conquered cities | `Amount`, `IsCapital` (optional) |
| `REQUIREMENT_PLAYER_RAZED_X_CITIES` | Razed cities | `Amount` |
| `REQUIREMENT_PLAYER_RECONQUERED_X_CITIES` | Reconquered cities | `Amount` |
| `REQUIREMENT_PLAYER_TRADES_WITH_X_PLAYERS` | Trade partners | `Amount` |
| `REQUIREMENT_PLAYER_HAS_X_TRADE_ROUTES_WITH_PLAYER` | Trade routes | `Amount`, `TradeRouteType` |
| `REQUIREMENT_PLAYER_HAS_X_VICTORY_POINTS` | Victory points | `VictoryPointType`, `Amount` |
| `REQUIREMENT_PLAYER_ELIGIBLE_CS_BONUS` | Eligible for city-state bonus | - |

**Example:**
```xml
<Requirement type="REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_BUILDINGS">
    <Argument name="BuildingType">BUILDING_TEMPLE</Argument>
    <Argument name="Amount">4</Argument>
</Requirement>
```

---

### Religion Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_PLAYER_IS_RELIGION_FOUNDER` | Founded religion | - |
| `REQUIREMENT_PLAYER_FOUNDED_RELIGION_WITH_BELIEF` | Has belief | `BeliefType` |
| `REQUIREMENT_FOUNDED_NO_RELIGION` | Has NOT founded religion | - |

**Example:**
```xml
<Requirement type="REQUIREMENT_FOUNDED_NO_RELIGION" Inverse="true"/>
<!-- Checks if player HAS founded a religion -->
```

---

### Game State Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_GAME_AGE_TYPE_MATCH` | Current age | `AgeType` |
| `REQUIREMENT_GAME_TURN_MAX_REACHED` | Max turns reached | - |
| `REQUIREMENT_PLAYER_DARK_AGE` | In dark age | - |
| `REQUIREMENT_PLAYER_DEFAULT_DEFEAT` | Default defeat | - |
| `REQUIREMENT_TEAM_DOMINATION_VICTORY` | Domination victory | - |
| `REQUIREMENT_TEAM_LEGACY_VICTORY` | Legacy victory | - |

**Age Types:** `AGE_ANTIQUITY`, `AGE_EXPLORATION`, `AGE_MODERN`

**Example:**
```xml
<Requirement type="REQUIREMENT_GAME_AGE_TYPE_MATCH">
    <Argument name="AgeType">AGE_ANTIQUITY</Argument>
</Requirement>
```

---

### Meta Requirements

| Requirement | Description | Arguments |
|-------------|-------------|-----------|
| `REQUIREMENT_REQUIREMENTSET_IS_MET` | Another RequirementSet passes | `RequirementSetId` |

**Example:**
```xml
<Requirement type="REQUIREMENT_REQUIREMENTSET_IS_MET">
    <Argument name="RequirementSetId">REQSET_UNIT_CLASS_INFANTRY</Argument>
</Requirement>
```

---

### Gossip Requirement (Flexible)

`REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_GOSSIPS` is a flexible requirement for Narrative Events. It checks for game events that have occurred.

| Argument | Description |
|----------|-------------|
| `GossipTypes` | Comma-separated gossip types |
| `Amount` | Minimum occurrences |
| Additional | Gossip-specific parameters |

**Gossip Types:**
- `GOSSIP_FOUNDED_CITY` - Founded a city
- `GOSSIP_CONSTRUCTED_BUILDING` - Built a building
- `GOSSIP_RESEARCHED_TECH` - Completed technology
- `GOSSIP_DISCOVERED_WONDER` - Built a wonder
- `GOSSIP_TRAINED_UNIT` - Trained a unit
- `GOSSIP_WON_BATTLE` - Won combat
- `GOSSIP_FOUNDED_RELIGION` - Founded religion

**Example:**
```xml
<Requirement type="REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_GOSSIPS">
    <Argument name="GossipTypes">GOSSIP_FOUNDED_CITY</Argument>
    <Argument name="Amount">3</Argument>
</Requirement>
```

**With specific building:**
```xml
<Requirement type="REQUIREMENT_PLAYER_HAS_AT_LEAST_NUM_GOSSIPS">
    <Argument name="GossipTypes">GOSSIP_CONSTRUCTED_BUILDING</Argument>
    <Argument name="ConstructibleType">BUILDING_MARKET</Argument>
</Requirement>
```

---

### Common Predefined RequirementSets

| RequirementSetId | Description |
|------------------|-------------|
| `Met` | Always passes (for LINKED events) |
| `REQSET_URBAN_PLOTS` | Urban or city center plots |
| `REQSET_RURAL_PLOTS` | Rural plots |
| `REQSET_ONLY_CITIES` | Full cities only |
| `REQSET_ONLY_TOWNS` | Towns only |
| `REQSET_BIOME_TUNDRA` | Tundra biome |
| `REQSET_BIOME_DESERT` | Desert biome |
| `REQSET_UNIT_CLASS_INFANTRY` | Infantry units |
| `REQSET_UNIT_CLASS_MOUNTED` | Mounted units |
| `REQSET_UNIT_CLASS_NAVAL` | Naval units |
| `REQSET_PLAYER_IS_AI` | AI players |
| `REQSET_PLAYER_IS_MAJOR` | Major civilizations |

---

## See Also

- [Modinfo-Files](Modinfo-Files) - Complete modinfo reference
- [modifiers-Overview](modifiers-Overview) - Modifier system guide
- [Database Modding](Getting-Started) - Getting started guide
- [tutorials-Adding-Policies](tutorials-Adding-Policies) - Policy tutorial
