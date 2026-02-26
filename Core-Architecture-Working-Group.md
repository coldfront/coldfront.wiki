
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
