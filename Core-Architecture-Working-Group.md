
The Core Architecture Working Group is tasked with the following items.  
* Identifying functionality that should be migrated out of the core and into plugins.
* Proposing code and process changes that will make it easier to upgrade and update the software while still allowing users the ability to heavily customize to their specific HPC sites needs. 



# Initial items of discussion

* The need to define what the ColdFront software considers its goal, and appropriate features for the "Core".
	- Clearer guidelines on what would be accepted as PRs and process on how to submit, and who merges them.

* What we might want to use as a core change review process.

* The concept of implementing a version 2.0 to introduce the new breaking changes that will probably be needed to some key areas.  With most or all future development on this version.  Possibly with a stated commitment that this version will be easier for sites to pull updates from in the future.  
	- Identify main pain points with upgrading and work to address as part of this
		- Plugin architecture is a probable starting point - https://github.com/ubccr/coldfront/discussions/753#discussioncomment-14287367
		- Looking to use other extensible Django projects as a model for how to make extensible, https://github.com/netbox-community/netbox?tab=readme-ov-file 

* Expanding auth to support providers such as SAML2 and/or OIDC 

* Other items touched on
	- Code Standards, a lot of work has already been done here recently
	- Security and Accessibility - Standards, documentation, review
	- Providing examples of a couple ways one might implement ColdFront for those new to HPC, or starting from scratch.  i.e. explain a couple of the common PI - Project -Allocation models currently in use. 

# Overview of work to date

The ColdFront Core Architecture Working Group has been meeting biweekly since late 2025, bringing together contributors and administrators from institutions across the HPC community to collaboratively shape the future of ColdFront. The group's primary focus has been the design and planning of ColdFront 2.0 — a complete rebuild of the resource allocation system intended to address long-standing extensibility challenges. Unlike previous versions, the new release will require data migration through export and import processes rather than standard Django migrations, and is being built around a well-defined plugin API that makes subclassing and customization first-class concerns. A recurring theme across meetings has been reducing the friction that institutions experience when maintaining local modifications while staying current with upstream releases.

In addition to the overarching v2.0 design effort, the working group has worked through a range of concrete architectural and operational questions. These include how billing and reporting capabilities should be scoped (with agreement that full billing belongs as a community-supported plugin rather than in core), how the resource allocation data model should handle one-versus-many resource relationships, and how the user and permission system should be restructured for greater flexibility. The group has also addressed authentication strategy for v2, Slurm account synchronization challenges, and the importance of thorough documentation and community-contributed plugin examples. A beta demonstration at the PERC conference has served as a near-term milestone to drive progress toward a releasable version.

# Cold Front Version 2 Draft Proposal

This is a working list of the elements of a version 2.0 branch of cold front.

Continue notion that **CORE** is Projects, allocations and resources but enhanced with 
* Tagging - Similar to netbox
* Custom fields - Similar to netbox
* Define a python and REST API (to be used by worker queue, automation, etc)

Potentially add or significantly improve core functionality for:
* 	?Messaging and notifications (functionality to make it easier to optionally trigger on events and improvements to opt-in/out for users)
* 	?More robust options for access controls / permissions. Extend Django groups, etc?
* 	?Login framework that may make it easier to plugin whatever auth system a site uses (not committing to supporting specific auth systems -- may be more documentation / examples than architecture) -- it was suggested to review how Open OnDemand handles this as a potential reference point.
* 	?Fresh UI design (including possible shift from header menu, to sidebar menu format)

Library changes
* Move from django v4 to v5 (target date: before EOL of Django 4.2 -- Apr 2026)
* Move to bootstrap version 5
* Review status of all dependencies (Can they be updated with minimal changes, are they still supported, are they actually used, etc)

Goals
* 2.0 should not have anything that needs to be undone / removed from the code for common use cases?
* 2.0 should have a clear, documented, and scripted migration path from a TBD version of 1.x. Documentation to support migration decisions at sites with deployments that have diverged from 1.x.
