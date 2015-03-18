This document identifies the various roles that may be assigned to AskNature users and defines the parameters associated with each role. 

# Role Overview

Initially, AskNature is being relaunched with four user roles that each build on the capability of the last: **unregistered**, **participant**, **editor**, and **admin**. Generally, **unregistered** users are able to view all public content, **participants** are able to create/edit/archive their own content and create relationships between their content and other public content, **editors** are able to create, update, and archive _all_ content, and **admins** are able to do all this plus create/modify/delete users (including role assignment) and delete all content types.

These roles are described in more detail below:

## 0: Unregistered

* _Read_ all public navigation and detail views.
 * Includes public profile information associated with each user.
* See disabled tools available to **reader** users (tapping these tools will prompt users to create an account).
* _Create_ new **participant** accounts.
* Granted a short-term (three day) generic session based on IP that transfers any relevant activity/data [define this] to new accounts.
* "Like" or provide other positive tap-based feedback on relevant content.
* Share content.

## 1.1: Participant (Probationary)

* Default role for all user accounts migrated from existing legacy site.
* _Create_ new content entities:
 * Biological Strategy
 * Inspired Solution
 * Source
 * Context
 * Researcher
 * Collection
 * Media
 * Designed System
 * Comments (Inspired Ideas, Comments, etc)
* _Create_ relationships between content they have created and all public content.
* _Update_ all content entities and relationships they have created.
 * Includes adding/removing relationships between public content and personal Collection/s.
 * Includes updating their user profile.
* _Archive_ all content entities and relationships they have created.
* **Important:** All new content and relationships remain in "pending_approval" status and are _only visible to the author, editors, and admins_ until an **editor** or **admin** has manually "approved" at least one piece of content created by the author.
 * Note: Each content and relationship entity created by probationary **participants** appears in a queue on a console visible to **editors** and **admins**. Once at least one entity has been approved, the author's account is upgraded from _probationary_ to _approved_ and all remaining new content from that author is automatically approved.

## 1.2: Participant (Approved)

* All new and updated content and relationships are instantly approved.
* Flag content as inappropriate (when available).
* Annotate content (when available).
* Note: An **editor** or **admin** may place any _approved_ **participant** back on _probation_ at any time, at which point any new content created by that **participant** will again be subject to manual approval.

## 2: Editor

* _Read_ all editor console views.
 * Note: Includes tabulated list views of all content, relationship, and user entity types.
 * Note: Includes moderation console.
 * Note: Includes global activity feed.
* _Read_ tabulated content in all detail views that expose retrieved JSON data.
* _Read_ editorial flags, comments, and approval status on all entities.
* _Create_ new content entities as "AskNature Team" user:
 * All entities **participants** can create, plus:
   * Living System
* _Create_ **participant** user accounts.
* _Create_ relationships between all content as "AskNature Team" user.
* _Update_ all content entities and relationships owned by "AskNature Team" user (encompasses all previously unassigned entities).
* _Update_ editorial flags, comments, and approval status on all content and relationship entities.
* _Archive_ all entities and relationships owned by "AskNature Team" user.
* Reassign content ownership from "AskNature Team" user to any other user (this can only be undone by an **admin** or the user receiving ownership).
* Moderate entities created by _probationary_ **participants**.
 * Note: Approving an entity removes a **participant's** _probationary_ status.
* Add _probationary_ status to any **participant**.
* Add _removed_ status to any **participant**.

## 3.1: Admin (normal)

* _Create_ **participant**, **editor**, and **admin** users.
* _Read_ and _Update_ all public and private profile information in all **participant** and **editor** user accounts.
 * _Update_ role and status for all **participants** and **editors** (includes promoting users to **admin**).
* _Update_ any entity, except other **admin** users.
* _Archive_ any entity, except other **admin** users.
* _Delete_ any entity, except other **admin** users.

## 3.2: Admin (owner)

* _Update_, _Archive_, and _Delete_ any **admin** user.

# Future Roles

In the future, expect a more nuanced expansion of **participant** and **editor** role types, along with sets of permissions tied to group creation and management.

# Legacy Roles

Note that the legacy site already has a number of existing roles defined, which will _not_ be propagated to the new site. These existing roles include:
* Administrator
* Editor
* Metacurator
* I4c
* Moderator
* Photocurator

