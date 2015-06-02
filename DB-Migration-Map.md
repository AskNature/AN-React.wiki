## Introduction

This page describes the status of the data migration from the legacy AskNature mySQL relational schema to the new OrientDB graph schema, with references to the ETL files used to automate the OrientDB importing.

## Key

* **Original Table Name:** The name of the source table from the mySQL database.
* **Migration Status:**
 * **N:** Not marked for migration.
 * **Y:** Marked for migration.
 * **Y✔:** Successfully migrated.
* **New V Class Name/s:** The Vertex class names associated with this data in the OrientDB database.
* **New E Class Name/s:**
* **ETL File:** The most up-to-date ETL File used for this migration.


| Original Table Name | Migration Status | New V Class Name/s | New E Class Name/s | ETL File | Notes |
| ---               | ---   | ---   | ---   | ---   | ---   |
| activity          | N |
| activity_phrases  | N |
| app_privileges    | N | | | | Defines which user types can edit files with various draft-related designations. |
| *areas*             | Y✔✔ | **Phenomena**✔✔ | Phenomena>**ChildOf**>Phenomena✔✔, See *relations*. | ETLFunctionsCSV.json✔✔ | AKA Functions. This taxonomy will serve edges connecting solutions with mechanisms AND outcomes. FOr now, this class name is still "Function". |
| articles          | N |||| Not sure what to do with these yet. We'll probably just start from scratch, since 'articles' don't have many impacts on the graph. |
| *comments*          | Y | **Comments** | Users>**WroteComment**>Comments, [Challenges,InspiredSolutions,LifeSolutions,LivingSystem,Phenomena,Users]>**HasComment**>Comments | ETLCommentsJSON.json | Needs to be imported after dependencies (strategy, product, user). |
| content_excludes  | N |
| curators          | N | | | | There are a few potentially valuable bios in this table, but they're all part of a discontinued curator community.
| email-templates   | N |||| There are some potentially valuable templates in this table, but there's not a great reason for them to live in the new DB. |
| entities          | N |||| This is basically a syntax localization table, which the new app will take care of in a different way. |
| entity_privileges | N |
| error_log         | N |
| *experts*           | Y | **Experts**✔✔ | See *relations* | ETLExpertsJSON.json✔✔ | This will likely be deprecated, but is being migrated b/c we're not 100% sure what to do with it yet..
| *files*             | Y | **Media**✔ | [InspiredSolutions✔,LifeSolutions✔, Users✔]>**HasMedia**>Media, Users>**AddedMedia(Contributed)**>Media✔, See *s_files* | ETLFiles-wholeJSON.json✔ | |
| geocache          | N |||| This table is populated by a script that USED TO automatically assign geographic info to addresses entered by users in their bios. The script is now defunct and we don't need this data anyway. |
| groups            | N |||| Defunct service. We'll start from scratch with any future features. |
| group_members     | N |||| Assigned users and roles to various groups. |
| habitats          | N |||| We may introduce a similar class in the future, but will start from scratch if we do. |
| *highligted_content* | Y | **Collections** || ETLCollectionsJSON.json✔ | This table contains info on the hand-curated collections of related content. These will represent the first public "collections" that will be owned by the new "AskNature" user.
| invitations       | N |
| log               | N |
| *messages*          | Y | | Users>**SentMessage**>Messages, Users>**ReceivedMessage**>Messages | ETLsender-message-receiver_EdgeJSON.json | Not sure yet how/if these will be integrated, but some users may at least want a record of past conversations. |
| *message_data*      | Y | **Messages** | See *messages* | ETLMessagesJSON.json✔ | |
| *organisms*         | Y✔✔ | **LivingSystems**✔✔ | LivingSystem>**ChildSystemOf(ChildOf)**>LivingSystem✔✔ | ETLOrganismsCSV.json✔✔ | Not sure if we really need to house the entire (HUGE) Linnaean taxonomy in AskNature, but we do for now.
| organism_data_sources | N |||| This is a decent list of data sources, but it's not being actively used. |
| portal_layouts    | N |
| *products*          | Y✔✔ | **InspiredSolutions**✔✔ | See *relations*, *comments* | ETLProductsJSON.json✔✔ ||
| *reference_materials* | Y | **Sources**✔✔ | See *relations* | ETLReferenceJSON.json✔✔ ||
| *relations*         | Y | | [InspiredSolution✔✔,LifeSolution✔✔]>**HasOutcome**>Phenomena, InspiredSolution>**InspiredBy**>LifeSolution✔✔, InspiredSolution>**HasLivingSystem**>LivingSystem✔✔, [InspiredSolution✔✔,LifeSolution✔✔]>**StudiedBy**>Experts, [InspiredSolution✔✔,LifeSolution✔✔]>**FeaturedIn**>Sources, User>**Friends**>User✔✔, User>**Bookmarked**>[InspiredSolutions✔✔,LifeSolutions✔✔,Sources✔✔,Experts✔✔] | ETLRelations-productJSON.json✔✔, ETLRelations-strategyJSON.json✔✔, ETLRelations-userJSON.json✔✔ | This is a goal: User>**HasCollection**>Collections<**InCollection**<[InspiredSolution,LifeSolution] to replace the bookmarked thing. There were MANY user>user relationships labeled "Friend Request" but only a few hundred such user>user relationships that appeared to be approved. I only imported those. |
| schema_info       | N |
| search_history    | N |||| This will be exported and saved for posterity, though. |
| sessions          | N |||| Fun fact: AskNature keeps a log of every single session that's ever happened. 45 million and counting... |
| stats             | N |
| *strategies*        | Y✔✔ | **LifeSolutions**✔✔ | See *relations*, *comments* | ETLStrategiesCSV.json✔✔ | For now, this class is still named "Strategy"|
| s_activity        | N |||| Activity feed that would be mostly meaningless, unless we think there's value in cleaning data and showing who our most active users are from the get-go.|
| s_countries       | Y | **Countries (lists)** | Users>**LocatedIn(meta)**>Countries | ETLCountriesJSON.json ||
| *s_experts*         | Y | **ExpertTypes (lists)** | Experts>**ExpertType(meta)**>ExpertTypes | ETLs_expertsJSON.json | Research lab vs individual. This will likely be deprecated. |
| *s_files*           | Y | **Licenses (lists)** | Media>**HasLicense(meta)**>Licences | ETLs_filesJSON.json | This table just lists CC license types and links. Ultimately it doesn't make a whole lot of sense to keep this info stored here, since the list will almost always be out of date. |
| s_groups          | N |
| s_group_members   | N |
| s_habitats        | N |
| s_organisms       | N |||| Conservation status and general organism type. No reason to house this info here. |
| *s_products*        | Y | **DevelopmentPhases (lists)** | InspiredSolution>**InPhase(meta)**>DevelopmentPhase | ETLs_productsJSON.json |
| *s_reference_materials* | Y | **SourceTypes (lists)** | Sources>**IsType(meta)**>SourceType | ETLs_reference_materialsJSON.json ||
| s_relations       | N |
| *s_states*          | Y | **States (lists)** | Users>**LocatedIn(lists)**>States |
| s_timezones       | N |
| *s_users*           | Y | **Disciplines (lists)**, **Genders (lists)** | Users>**Practices(meta)**>Disciplines, Users>**HasGender(meta)**>Genders | ETLDisciplinesJSON.json, ETLGenders.json | Includes user disciplines and genders
| temp_text         | N |
| unspsc_classes    | N |
| unspsc_commodities | N |
| unspsc_families   | N |
| unspsc_segments   | N |
| *users*             | Y | **Users**✔✔ | See *relations*, *user_bans*, *s_states*, *s_countries*, *s_users*, *comments*, *messages* | ETLUsersJSON.json✔✔ ||
| *user_bans*         | Y | **Flags**✔✔ | User>**IsFlagged**✔✔>Flags((Blacklist)) | ETLUserbansJSON.json✔✔ | Not sure how to deal with this yet.. Ultimately we don't really need a whole class of duplicated user info; we just need an IsBanned edge between users/IPs and a "banned" node? OR, perhaps there could be shades of grey in a new (list)? For now, there's a V class called "Flags" with a record named "Blacklist" that are connected to previously flagged users with a "Flagged" edge. Nothing is being done with the blacklisted IP addresses not associated with a username.
| watchlist         | N |
| web_scrapes       | N |
| zinvisible_organizations | N |