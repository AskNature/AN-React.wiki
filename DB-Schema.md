# OrientDB Schema

AskNature's implementation of OrientDB consists of a graph made up of *Vertices* (commonly known as _nodes_) connected by *Edges* (commonly known as _relationships_). 

Each _@class_ of vertex and edge has a parent @class that contains similar @classes and can be used for bulk operations. The unordered list below indicates these parent/child relationships via indentation.

Each vertex @class may be connected to other vertex @classes by one or more predefined edge @classes. This edge map is too complex to share in this document, but may be viewed in [this public Google Sheet](https://docs.google.com/spreadsheets/d/1-wtCMfvhUSHrpEjPlkRNkJfkbxqmM33tWqEOxoL0wlo/edit?usp=sharing). 

## Vertices (@V)

* @Systems
 * @BSystems (Biological Systems)
    * @Communities (we'll probably tweak this to utilize ecoregion data)
    * @Populations
    * @Organisms
    * @OrganSystems
    * @Tissues
    * @Cells
    * @Organelles
    * @Molecules
 * @DSystems (Designed Systems)
* @Strategies
 * @BStrategies (Biological Strategies)
 * @DStrategies (Designed Strategies)
* @Concepts
 * @Context
 * @FM (Functions & Mechanisms)
 * @Collections
* @Links
 * @Stories
 * @Sources (Research & Reports)
 * @Citations
 * @Teams (Labs & Teams)
* @Feeds
 * @InspiredIdeas (Inspired Ideas)
 * @Comments
* @Media
 * @Images
 * @Diagrams
 * @Multimedia
* @Users (these sub-classes need to be discussed & resolved)
 * @LegacyUsers
 * @PassportUsers
* @Status
 * @ContentStatus (Content Status)
 * @UserStatus (User Status)
* @Meta
 * @Sectors

## Edges (@E)

* @HasSystem (Has System)
 * @HasBSystem (Has Biological System)
 * @HasDSystem (Has Designed System)
* @HasConcept (Has Concept)
 * @HasContext (Has Context)
 * @HasFunction (Has Function)
 * @HasMechanism (Has Mechanism)
 * @InCollection (In Collection)
* @References
 * @InspiredBy (Inspired By)
 * @BuiltOn (Built On)
 * @HasCitation (Has Citation)
 * @FeaturedIn (Featured In)
 * @StudiedBy (Studied By)
 * @OfInterestTo (Of Interest To)
* @HasFeedback
 * @HasInspiredIdea
 * @HasComment
* @HasMedia (Has Media)
 * @FeaturedImage (Featured Image)
* @ChildOf (Child Of)
 * @ChildSystemOf (Child System Of)
* @Contributed
 * @AddedComment (Added Comment)
 * @AddedContent (Added Content)
    * @AddedMedia (Added Media)
    * @AddedSystem (Added System)
    * @AddedStrategy (Added Strategy)
    * @AddedConcept (Added Concept)
        * @AddedCollection (Added Collection)
    * @AddedReference (Added Reference)
 * @AddedEdge (Added Edge)
    * @AddedToCollection (Added To Collection)
 * @AddedFlag (Added Flag)
 * @AddedFriend (Added Friend)
 * @CollaboratedOn (Collaborated On)
* @HasStatus (Has Status)
 * @HasFlag (Has Flag)
* @HasMeta (Has Meta)
 * @InSector (In Sector)
 * @InterestedIn (Interested In)

