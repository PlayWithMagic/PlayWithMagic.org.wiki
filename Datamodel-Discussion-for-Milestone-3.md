Datamodel Discussion for Milestone 3

![Datamodel](https://github.com/PlayWithMagic/PlayWithMagic/raw/master/database/datamodel.png)

### Datamodel Conventions
  * Table names are singular
  * Boolean columns end in _yn
  * Name-Description tables contain entity_UID, entity_name, entity_description, entity_order (at least).

### Datamodel Notes / Decisions
  * magician.birthdate = I’m thinking in the UI, we ask for their birth year (or year+month) but avoid a specific birthdate — this is for PII concerns.

### Datamodel Questions / TODO / Parking Lot / Action Items
  * Do we maintain the ‘cart’ or ‘candidate routines’ in the database or just in the session state?  Does that complicate our model in any way?
  * How detailed do we want to get into some of the 1-to-many Magician and Routine elements to capture?  Favorite youtube video is the talking point.
  * I propose we model community rating until later.
  * I modeled sets to only have one venue (routines can have many venues).  Is that OK?
  * Review the model for null values (track down my old schema checklist)
  * Not going to get into hierarchical effects for now
  * Haven’t modeled attribution yet.
  * Should we use the name ‘image’ or ‘avatar’?
