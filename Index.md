# Cross-Reference Index

This index provides quick lookup for all documented systems, tables, types, and concepts across the Civ VII Modding API documentation.

## Quick Navigation

- [By Topic](#by-topic)
- [Database Tables](#database-tables)
- [Type Kinds](#type-kinds)
- [Effect Types](#effect-types)
- [Collection Types](#collection-types)
- [Requirement Types](#requirement-types)
- [Common Modding Tasks](#common-modding-tasks)

---

## By Topic

### Civilizations & Leaders
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Civilization definition | [Civilizations](database-Civilizations) | [Types](database-Types-and-Kinds) |
| Leader definition | [Leaders](database-Leaders) | [Civilizations](database-Civilizations) |
| Unique abilities | [Civilizations](database-Civilizations), [Leaders](database-Leaders) | [Modifiers](modifiers-Overview) |
| Starting bias | [Starting Bias](civilization-creation-Starting-Bias) | [Map-Terrain](database-Map-Terrain) |
| AI behavior/agendas | [AI Behavior](civilization-creation-AI-Behavior) | [Leaders](database-Leaders) |
| Civilization colors | [Art Assets](technical-reference-Art-Assets) | [Civilizations](database-Civilizations) |

### Units & Combat
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Unit creation | [Units](database-Units) | [Types](database-Types-and-Kinds) |
| Unit abilities | [Units](database-Units) | [Modifiers](modifiers-Overview) |
| Promotions | [Promotions](units-Promotions) | [Units](database-Units) |
| Great People | [Great People](units-Great-People) | [Units](database-Units) |
| Combat stats | [Units](database-Units) | [Promotions](units-Promotions) |
| Spy units | [Espionage](espionage-Overview) | [Units](database-Units) |

### Buildings & Districts
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Building creation | [Buildings](database-Buildings) | [Types](database-Types-and-Kinds) |
| Building yields | [Buildings](database-Buildings) | [Modifiers](modifiers-Overview) |
| District placement | [Buildings](database-Buildings) | [Map-Terrain](database-Map-Terrain) |
| Wonders | [Buildings](database-Buildings) | [Victory](victory-conditions-Overview) |

### Technology & Civics
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Technology tree | [Technology Trees](technology-civics-Technology-Trees) | [Types](database-Types-and-Kinds) |
| Adding technologies | [Technology Trees](technology-civics-Technology-Trees) | [Modifiers](modifiers-Overview) |
| Civic tree | [Civic Trees](technology-civics-Civic-Trees) | [Types](database-Types-and-Kinds) |
| Traditions (policies) | [Civic Trees](technology-civics-Civic-Trees) | [Modifiers](modifiers-Overview) |
| Governments | [Governments](technology-civics-Governments) | [Golden Ages](mechanics-Era-Score) |
| Tech boosts | [Technology Trees](technology-civics-Technology-Trees) | [Modifiers](modifiers-Overview) |

### Victory & Legacy
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Victory conditions | [Victory Conditions](victory-conditions-Overview) | [Legacy Paths](legacy-paths-Overview) |
| Legacy paths | [Legacy Paths](legacy-paths-Overview) | [Victory](victory-conditions-Overview) |
| Age transitions | [Legacy Paths](legacy-paths-Overview) | [Era Score](mechanics-Era-Score) |
| Legacy points | [Era Score](mechanics-Era-Score) | [Legacy Paths](legacy-paths-Overview) |
| Golden ages | [Era Score](mechanics-Era-Score) | [Governments](technology-civics-Governments) |
| Dark ages | [Era Score](mechanics-Era-Score) | [Legacy Paths](legacy-paths-Overview) |

### Maps & Resources
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Map scripts | [Maps & Resources](maps-resources-Overview) | [JavaScript](javascript-Overview) |
| Terrain types | [Map-Terrain](database-Map-Terrain) | [Starting Bias](civilization-creation-Starting-Bias) |
| Features | [Map-Terrain](database-Map-Terrain) | [Maps](maps-resources-Overview) |
| Natural wonders | [Map-Terrain](database-Map-Terrain) | [Maps](maps-resources-Overview) |
| Resources | [Maps & Resources](maps-resources-Overview) | [Modifiers](modifiers-Overview) |
| Climate/biomes | [Maps & Resources](maps-resources-Overview) | [Map-Terrain](database-Map-Terrain) |

### Religion
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Religion system | [Religion](religion-Overview) | [Modifiers](modifiers-Overview) |
| Beliefs | [Religion](religion-Overview) | [Effect Types](modifiers-Effect-Types) |
| Pantheons | [Religion](religion-Overview) | [Buildings](database-Buildings) |

### Diplomacy & Espionage
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Diplomacy actions | [Diplomacy](diplomacy-Overview) | [Modifiers](modifiers-Overview) |
| Relationships | [Diplomacy](diplomacy-Overview) | [AI Behavior](civilization-creation-AI-Behavior) |
| Favor/grievances | [Diplomacy](diplomacy-Overview) | [Effect Types](modifiers-Effect-Types) |
| Espionage operations | [Espionage](espionage-Overview) | [Diplomacy](diplomacy-Overview) |
| Spy promotions | [Espionage](espionage-Overview) | [Promotions](units-Promotions) |

### Independents
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| City-states | [Independents](independents-Overview) | [Diplomacy](diplomacy-Overview) |
| Tribes | [Independents](independents-Overview) | [Units](database-Units) |
| Barbarians | [Independents](independents-Overview) | [Units](database-Units) |

### Events & Narrative
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Narrative events | [Narrative](narrative-Overview) | [JavaScript](javascript-Overview) |
| Event triggers | [Narrative](narrative-Overview) | [Requirements](modifiers-Requirement-Types) |
| Event choices | [Narrative](narrative-Overview) | [Modifiers](modifiers-Overview) |

### Technical
| Topic | Primary Doc | Related Docs |
|-------|-------------|--------------|
| Modifier system | [Modifiers Overview](modifiers-Overview) | All gameplay docs |
| Effect types | [Effect Types](modifiers-Effect-Types) | [Modifiers](modifiers-Overview) |
| Collections | [Collection Types](modifiers-Collection-Types) | [Modifiers](modifiers-Overview) |
| Requirements | [Requirement Types](modifiers-Requirement-Types) | [Modifiers](modifiers-Overview) |
| JavaScript API | [JavaScript](javascript-Overview) | [Narrative](narrative-Overview) |
| Localization | [Localization](technical-reference-Localization) | All content docs |
| Art assets | [Art Assets](technical-reference-Art-Assets) | [Units](database-Units), [Buildings](database-Buildings) |
| ModInfo | [ModInfo Files](Modinfo-Files) | [Getting Started](Getting-Started) |
| Types & Kinds | [Types and Kinds](database-Types-and-Kinds) | All database docs |

---

## Database Tables

### Core Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Types` | Register all game entities | [Types and Kinds](database-Types-and-Kinds) |
| `Kinds` | Define entity categories | [Types and Kinds](database-Types-and-Kinds) |

### Civilization Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Civilizations` | Define civilizations | [Civilizations](database-Civilizations) |
| `CivilizationTraits` | Link civs to abilities | [Civilizations](database-Civilizations) |
| `Leaders` | Define leaders | [Leaders](database-Leaders) |
| `LeaderTraits` | Link leaders to abilities | [Leaders](database-Leaders) |
| `CivilizationLeaders` | Link leaders to civs | [Leaders](database-Leaders) |
| `StartBiases` | Terrain preferences | [Starting Bias](civilization-creation-Starting-Bias) |

### Unit Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Units` | Define units | [Units](database-Units) |
| `Unit_Abilities` | Link abilities | [Units](database-Units) |
| `UnitPromotions` | Define promotions | [Promotions](units-Promotions) |
| `UnitPromotionClasses` | Promotion trees | [Promotions](units-Promotions) |
| `GreatPersonClasses` | Great person types | [Great People](units-Great-People) |
| `GreatPersonIndividuals` | Specific great people | [Great People](units-Great-People) |

### Building Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Buildings` | Define buildings | [Buildings](database-Buildings) |
| `Building_YieldChanges` | Building yields | [Buildings](database-Buildings) |
| `Districts` | Define districts | [Buildings](database-Buildings) |

### Technology & Civic Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Technologies` | Define techs | [Technology Trees](technology-civics-Technology-Trees) |
| `TechnologyPrereqs` | Tech prerequisites | [Technology Trees](technology-civics-Technology-Trees) |
| `Civics` | Define civics | [Civic Trees](technology-civics-Civic-Trees) |
| `Traditions` | Define policies | [Civic Trees](technology-civics-Civic-Trees) |
| `Governments` | Define governments | [Governments](technology-civics-Governments) |
| `GoldenAges` | Golden age bonuses | [Era Score](mechanics-Era-Score) |

### Map Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Terrains` | Terrain types | [Map-Terrain](database-Map-Terrain) |
| `Features` | Map features | [Map-Terrain](database-Map-Terrain) |
| `Resources` | Resource types | [Maps & Resources](maps-resources-Overview) |
| `NaturalWonders` | Natural wonders | [Map-Terrain](database-Map-Terrain) |

### Religion Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Religions` | Define religions | [Religion](religion-Overview) |
| `BeliefClasses` | Belief categories | [Religion](religion-Overview) |
| `Beliefs` | Define beliefs | [Religion](religion-Overview) |
| `BeliefModifiers` | Belief effects | [Religion](religion-Overview) |

### Diplomacy Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `DiplomacyActions` | Diplomatic actions | [Diplomacy](diplomacy-Overview) |
| `DiplomacyActionGroups` | Action categories | [Diplomacy](diplomacy-Overview) |
| `DiplomacyRelationships` | Relationship levels | [Diplomacy](diplomacy-Overview) |
| `DiplomacyFavorEvents` | Favor sources | [Diplomacy](diplomacy-Overview) |
| `DiplomacyGrievanceEvents` | Grievance sources | [Diplomacy](diplomacy-Overview) |

### Victory & Legacy Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Victories` | Victory conditions | [Victory Conditions](victory-conditions-Overview) |
| `AgeProgressions` | Legacy paths | [Legacy Paths](legacy-paths-Overview) |
| `AgeProgressionMilestones` | Milestone thresholds | [Legacy Paths](legacy-paths-Overview) |
| `AgeProgressionRewards` | Milestone rewards | [Legacy Paths](legacy-paths-Overview) |

### Modifier Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `Modifiers` | XML modifier definitions | [Modifiers](modifiers-Overview) |
| `ModifierArguments` | Modifier parameters | [Modifiers](modifiers-Overview) |
| `Requirements` | Condition definitions | [Requirements](modifiers-Requirement-Types) |
| `RequirementSets` | Grouped requirements | [Requirements](modifiers-Requirement-Types) |

### Art & Localization Tables
| Table | Purpose | Documentation |
|-------|---------|---------------|
| `LocalizedText` | Translated strings | [Localization](technical-reference-Localization) |
| `IconTextureAtlases` | Icon atlases | [Art Assets](technical-reference-Art-Assets) |
| `IconDefinitions` | Icon mappings | [Art Assets](technical-reference-Art-Assets) |

---

## Type Kinds

| Kind | Usage | Documentation |
|------|-------|---------------|
| `KIND_CIVILIZATION` | Civilizations | [Civilizations](database-Civilizations) |
| `KIND_LEADER` | Leaders | [Leaders](database-Leaders) |
| `KIND_TRAIT` | Abilities/traits | [Civilizations](database-Civilizations) |
| `KIND_UNIT` | Units | [Units](database-Units) |
| `KIND_BUILDING` | Buildings | [Buildings](database-Buildings) |
| `KIND_DISTRICT` | Districts | [Buildings](database-Buildings) |
| `KIND_TECHNOLOGY` | Technologies | [Technology Trees](technology-civics-Technology-Trees) |
| `KIND_CIVIC` | Civics | [Civic Trees](technology-civics-Civic-Trees) |
| `KIND_TRADITION` | Policies | [Civic Trees](technology-civics-Civic-Trees) |
| `KIND_GOVERNMENT` | Governments | [Governments](technology-civics-Governments) |
| `KIND_GOLDEN_AGE` | Golden ages | [Era Score](mechanics-Era-Score) |
| `KIND_RESOURCE` | Resources | [Maps & Resources](maps-resources-Overview) |
| `KIND_TERRAIN` | Terrains | [Map-Terrain](database-Map-Terrain) |
| `KIND_FEATURE` | Features | [Map-Terrain](database-Map-Terrain) |
| `KIND_RELIGION` | Religions | [Religion](religion-Overview) |
| `KIND_BELIEF` | Beliefs | [Religion](religion-Overview) |
| `KIND_BELIEF_CLASS` | Belief categories | [Religion](religion-Overview) |
| `KIND_PROMOTION` | Unit promotions | [Promotions](units-Promotions) |
| `KIND_GREAT_PERSON_CLASS` | Great person types | [Great People](units-Great-People) |
| `KIND_GREAT_PERSON_INDIVIDUAL` | Specific great people | [Great People](units-Great-People) |
| `KIND_DIPLOMACY_ACTION` | Diplomatic actions | [Diplomacy](diplomacy-Overview) |
| `KIND_DIPLOMACY_ACTION_GROUP` | Action groups | [Diplomacy](diplomacy-Overview) |
| `KIND_VICTORY` | Victory conditions | [Victory Conditions](victory-conditions-Overview) |
| `KIND_AGE_PROGRESSION` | Legacy paths | [Legacy Paths](legacy-paths-Overview) |
| `KIND_INDEPENDENT` | Independents | [Independents](independents-Overview) |

---

## Effect Types

### Yield Effects
| Effect | Description | Documentation |
|--------|-------------|---------------|
| `EFFECT_CITY_ADJUST_YIELD` | City yield bonus | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_PLOT_ADJUST_YIELD` | Plot yield bonus | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_PLAYER_GRANT_YIELD` | One-time yield | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_TRADE_ROUTE_ADJUST_YIELD` | Trade route yields | [Effect Types](modifiers-Effect-Types) |

### Unit Effects
| Effect | Description | Documentation |
|--------|-------------|---------------|
| `EFFECT_ADJUST_UNIT_COMBAT_STRENGTH` | Combat bonus | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_ADJUST_UNIT_MOVEMENT` | Movement bonus | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_GRANT_ABILITY` | Grant ability | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_ADJUST_UNIT_EXPERIENCE` | XP modifier | [Effect Types](modifiers-Effect-Types) |

### Production Effects
| Effect | Description | Documentation |
|--------|-------------|---------------|
| `EFFECT_CITY_ADJUST_WONDER_PRODUCTION` | Wonder bonus | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_CITY_ADJUST_UNIT_PRODUCTION` | Unit production | [Effect Types](modifiers-Effect-Types) |
| `EFFECT_CITY_ADJUST_BUILDING_PRODUCTION` | Building production | [Effect Types](modifiers-Effect-Types) |

### Diplomacy Effects
| Effect | Description | Documentation |
|--------|-------------|---------------|
| `EFFECT_ADJUST_PLAYER_DIPLOMACY_FAVOR` | Modify favor | [Diplomacy](diplomacy-Overview) |
| `EFFECT_GRANT_DIPLOMATIC_VISIBILITY` | Grant visibility | [Espionage](espionage-Overview) |

See [Effect Types](modifiers-Effect-Types) for complete list.

---

## Collection Types

| Collection | Target | Documentation |
|------------|--------|---------------|
| `COLLECTION_PLAYER_CITIES` | All player cities | [Collection Types](modifiers-Collection-Types) |
| `COLLECTION_PLAYER_UNITS` | All player units | [Collection Types](modifiers-Collection-Types) |
| `COLLECTION_CITY_BUILDINGS` | Buildings in city | [Collection Types](modifiers-Collection-Types) |
| `COLLECTION_OWNER` | Owning player | [Collection Types](modifiers-Collection-Types) |
| `COLLECTION_PLAYER_PLOT_YIELDS` | All plot yields | [Collection Types](modifiers-Collection-Types) |
| `COLLECTION_ALL_PLAYERS` | All players | [Collection Types](modifiers-Collection-Types) |

See [Collection Types](modifiers-Collection-Types) for complete list.

---

## Requirement Types

| Requirement | Check | Documentation |
|-------------|-------|---------------|
| `REQUIREMENT_CITY_HAS_BUILDING` | Building in city | [Requirement Types](modifiers-Requirement-Types) |
| `REQUIREMENT_PLAYER_HAS_TECHNOLOGY` | Tech researched | [Requirement Types](modifiers-Requirement-Types) |
| `REQUIREMENT_PLOT_TERRAIN_TYPE_MATCHES` | Terrain match | [Requirement Types](modifiers-Requirement-Types) |
| `REQUIREMENT_UNIT_TAG_MATCHES` | Unit tag check | [Requirement Types](modifiers-Requirement-Types) |
| `REQUIREMENT_PLAYER_IS_RELIGION_FOUNDER` | Religion founder | [Religion](religion-Overview) |

See [Requirement Types](modifiers-Requirement-Types) for complete list.

---

## Common Modding Tasks

### "I want to create a..."

| Task | Primary Docs | Key Steps |
|------|--------------|-----------|
| New civilization | [Civilizations](database-Civilizations), [Leaders](database-Leaders) | 1. Register types 2. Define civ 3. Add leader 4. Create traits |
| New unit | [Units](database-Units), [Art Assets](technical-reference-Art-Assets) | 1. Register type 2. Define stats 3. Add abilities 4. Set icon |
| New building | [Buildings](database-Buildings) | 1. Register type 2. Define building 3. Add yields 4. Set prereqs |
| New technology | [Technology Trees](technology-civics-Technology-Trees) | 1. Register type 2. Define tech 3. Set prerequisites 4. Add unlocks |
| New civic | [Civic Trees](technology-civics-Civic-Trees) | 1. Register type 2. Define civic 3. Set prerequisites |
| New policy/tradition | [Civic Trees](technology-civics-Civic-Trees) | 1. Register type 2. Define tradition 3. Add modifiers |
| New government | [Governments](technology-civics-Governments) | 1. Register type 2. Define government 3. Add golden ages |
| New resource | [Maps & Resources](maps-resources-Overview) | 1. Register type 2. Define resource 3. Set placement 4. Add icon |
| New belief | [Religion](religion-Overview) | 1. Register type 2. Define belief 3. Link modifiers |
| Custom modifier | [Modifiers](modifiers-Overview) | 1. Choose effect 2. Choose collection 3. Add requirements 4. Set arguments |
| New narrative event | [Narrative](narrative-Overview) | 1. Define event 2. Add triggers 3. Create choices 4. Set outcomes |

### "How do I..."

| Question | Answer Location |
|----------|-----------------|
| Add yields to a building? | [Buildings](database-Buildings) - Building_YieldChanges |
| Make something unlock with a tech? | [Technology Trees](technology-civics-Technology-Trees) - TechnologyUnlocks |
| Create a conditional bonus? | [Modifiers](modifiers-Overview) - SubjectRequirements |
| Add localized text? | [Localization](technical-reference-Localization) - LocalizedText table |
| Create icons for my content? | [Art Assets](technical-reference-Art-Assets) - Icon atlas system |
| Package my mod? | [ModInfo Files](Modinfo-Files) - Mod structure |
| Make AI prefer something? | [AI Behavior](civilization-creation-AI-Behavior) - AI lists |
| Add a starting bias? | [Starting Bias](civilization-creation-Starting-Bias) - StartBiases |

---

## File Types Quick Reference

| Extension | Purpose | Documentation |
|-----------|---------|---------------|
| `.xml` | Database definitions | [Types and Kinds](database-Types-and-Kinds) |
| `.sql` | SQL database queries | [Types and Kinds](database-Types-and-Kinds) |
| `.js` | JavaScript gameplay scripts | [JavaScript](javascript-Overview) |
| `.modinfo` | Mod packaging | [ModInfo Files](Modinfo-Files) |
| `.dds` | Texture/icon images | [Art Assets](technical-reference-Art-Assets) |
| `.gr2` | 3D models | [Art Assets](technical-reference-Art-Assets) |

---

## See Also

- [Getting Started](Getting-Started) - Initial setup
- [ModInfo Files](Modinfo-Files) - Mod packaging
- [Types and Kinds](database-Types-and-Kinds) - Type system fundamentals
- [Modifiers Overview](modifiers-Overview) - Gameplay effect system
