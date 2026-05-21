The Core Architecture Working Group meets every other week on Thursday at 3PM Eastern time.

## 5/21/2026 Meeting Summary


### Resource Allocation System Demonstration
Matthew demonstrated a new system for managing resource allocation forms in Coldfront at IU, which automatically generates forms based on available resources and handles different requirements for various services. The system uses two main plugins: a customizable forms plugin for basic forms and a Coldfront Custom Resources plugin for more complex setups, with additional functionality implemented through allocation attribute types and persistent functions. When asked about upgrade experiences, Matthew explained that while moving customizations to plugins has helped, upgrading Coldfront still requires significant effort due to existing core modifications and ongoing conflicts throughout the codebase.
### Coldfront Upgrade Strategy Discussion
Chris discussed challenges with upgrading Coldfront while maintaining customizations in a separate app, expressing uncertainty about whether to benefit from new releases while keeping his customizations isolated. Andrew suggested using subclassing instead of overriding core functionality, though acknowledged this approach has its limits. John proposed categorizing customizations as either cosmetic or logical changes to improve the upgrade process, while Matthew noted that formatting changes caused by Coldfront following PEP 8 standards led to numerous small conflicts during recent upgrades.
### Coldfront Version 2.0 Design Goals
The team discussed design goals for version 2.0, with John suggesting that all actions should send signals even if not immediately used, and Simon proposing to make subclassing a first-class citizen with better documentation. Andrew confirmed that subclassing and mixins are already part of the current direction for plugin development. Raminder suggested scheduling a discussion at work or in a community meeting to showcase progress and provide direction. Andrew raised a question about authentication approaches, specifically whether Coldfront should support local user management beyond just authentication integration, and Simon shared that his site initially planned to use Coldfront for local user management but had to abandon that approach due to Coldfront's current design.
### Coldfront Version 2 Authentication
The team discussed authentication features for Coldfront version 2, focusing on local logins versus integration with external systems. Andrew proposed implementing a lighter-weight authentication approach using Django SocialAuth rather than full user management functionality, which would support various authentication mechanisms without local password management. The group explored the idea of implementing an invite system that would allow project owners to add users through an email verification process, with users authenticating through their institution's systems. Several team members reported successful testing of version 2, with Robert's student successfully setting up the system and handling a large user database. The team also discussed plugin development resources and migration strategies from version 1 to version 2.
## 5/7/2026 Meeting Summary

### 1.1.8 Release Progress Update
The team met to discuss the upcoming 1.1.8 release, with Andrew reporting that CCR has been running the branch in production for about a week without issues. Andrew mentioned that there were a few minor adjustments needed for the SLRM integration but overall everything was working well. He also discussed a pull request to add support for serving ColdFront from a sub-path, which could be useful for Kubernetes deployments.

The team discussed the upcoming 1.1.8 release, with Andrew planning to include bug fixes and Cecilia's PR for changing the money field. They also explored the topic of custom forms for version V2, particularly focusing on the current use of Django Crispy forms and potential alternatives. Cecilia highlighted the need for customizable project request forms, noting that some centers might want additional fields or the ability to control project naming, while others might want to remove certain attributes.
### V1 Customization and Permissions Discussion
Andrew and Cecilia discussed the customization capabilities in V1, focusing on the use of custom fields. Andrew explained that while custom fields can be added to forms and appear on them, V1 offers additional control through permissions, allowing certain fields to be read-only or hidden from specific user roles. Cecilia inquired about restricting read access for certain fields, and Andrew confirmed this functionality is available. They also touched on the limitations of V1 for completely customizing form layouts, suggesting that more extensive customization might require plugin development.
### ColdFront Form Customization Approaches
The team discussed approaches to form customization in ColdFront. Andrew proposed allowing administrators to define custom form classes through configuration, similar to allocation workflows. Cecilia suggested documenting a workaround for removing fields by overriding form HTML templates. John emphasized the importance of proper documentation, particularly examples of how to customize forms without extensive code modifications, noting that while complete customization is possible, it may require some coding knowledge. The discussion highlighted that custom fields through the GUI could address many use cases without programming.
### Custom Forms Framework Challenges
John discussed the challenges with custom forms and fields in their framework, emphasizing the importance of consistency and avoiding scope creep. He noted that different methodologies used by different developers in the past created confusion for new users. John suggested finding a balance between flexibility for customizations and maintaining a consistent system, and recommended deferring to Andrew, who has been doing most of the related work.
### Form Customization and Rendering Approaches
The team discussed form customization approaches, with Andrew noting that custom fields are about 80% complete and suggesting plugins as a way to handle more advanced functionality. The discussion focused on rendering libraries, with Andrew expressing interest in exploring Django Formset due to its support for multiple UI frameworks like Bootstrap and Tailwind. Several team members, including Simon and John, shared their experiences with embedding JSON data in form fields, with John mentioning the use of JSON fields for storing metadata in a project framework.
### Custom Forms Plugin Development Discussion
Matthew explained his approach to handling custom forms by creating a separate plugin that replaces the current allocation form with a page listing available resources. John mentioned adding custom attributes to resources, including labels and default values, which allows for dynamic form generation based on resource needs. Matthew clarified that while the setup code is open source, the custom forms themselves contain proprietary logic and are not open source. When asked about custom models, Matthew confirmed he didn't need to create new models since the automatic attribute creation system handles the data filling. The discussion concluded with Andrew inquiring about how Matthew's current solution compares to the POC version 2, particularly regarding resource attributes and custom fields, though this part of the conversation was not completed in the transcript.
### Custom Form Validation Development Updates
Matthew discussed his work on customizing forms with additional validation rules, including field validation for storage paths. He agreed to demonstrate this functionality at the next meeting to help inform the development of V2. John inquired about the stability of the proof of concept and raised questions about distinguishing between core ColdFront functionality and plugins, which remains an ongoing discussion.
### ColdFront V2 Development Updates
The team discussed ColdFront version 2 development, with Andrew presenting a new approach to resource attributes that defines them in one place rather than attaching them individually to each resource. Chris Barnett shared his custom model that automatically creates allocation attributes, and the team agreed to review V2 to provide feedback. The group also addressed security concerns regarding Python and JavaScript packages, with Cecilia and John noting their current practices for monitoring and updating dependencies. Finally, Chris announced plans to demonstrate his storage plugin at the next meeting, which works with both Vast and TrueNAS, and the team discussed the potential for creating plugins that work across both ColdFront version 1 and 


## 2/12/2026 Meeting Summary

### Quick recap
The meeting focused on Chris's presentation of customizations and developments made to Coldfront, including changes to templates, user roles, and a plugin for managing HPC accounts. Participants discussed challenges with current development practices, such as the need for core code modifications and the potential benefits of breaking large templates into smaller, reusable components. The group explored ideas for improving the system's architecture, including the creation of APIs for complex actions and the integration of HTMX for partial updates. Andrew introduced a new Git workflow, separating the main stable version from a develop branch for experimental changes, and outlined plans for the next major release. The discussion concluded with a consensus on the importance of maintaining backward compatibility for existing customizations while allowing for future architectural improvements.
### Next steps
- Jay: Summarize the meeting notes and share the recording with those who were not present.
- Cecilia: Work on a PR to create a project.archive function and/or start work on the notification center functionality.
- Andrew: Continue preliminary work on the new Coldfront develop branch, including merging the custom user model PR, and prepare a demo of architectural/code changes for the next architecture meeting.
- All interested parties: Test the main branch to ensure stability before the 1.1.8 release.
- Simon: Merge recent Django CVE updates into main.
- Andrew: At the next architecture meeting, present a demo of the 2.0 code/architecture changes and solicit feedback.
- All contributors: Continue submitting PRs for customizations and bug fixes to the main branch as appropriate.
- All contributors: Focus new feature development and PRs on the develop branch, following the new Git workflow, as the develop branch gains momentum.
- Andrew: Consider creating an LTS 1.x branch for ongoing support of customized 1.1.x sites during the 2.0 transition.
- All contributors: Prioritize ensuring a migration path from 1.1.x to 2.x for standard features.
### Summary
#### Coldfront Plugin Development Discussion
The meeting focused on Chris from Tufts presenting work on customizations and a plugin for Coldfront, which may serve as frameworks for future development. Jay mentioned that the demonstration would be recorded for those not present. The discussion aimed to improve application upgrade processes and separate functionality within the application.
#### Coldfront Customization and Interface Updates
Chris demonstrated how he has structured his Coldfront implementation, including a parent directory with Coldfront itself, settings, and a Coldfront Branding directory containing static resources and templates. He showed how he customized the interface by modifying templates and CSS, making changes such as replacing "PI" with "owner," reordering the allocation table, and adding breadcrumbs. The modifications focused on improving information hierarchy and hiding unnecessary details for regular users while providing more information for super users and project owners.
Enhanced Change Request Interface
Chris demonstrated changes to the change request interface, including moving it to the project level and adding a list of pending changes for allocations to provide context for users. He explained that while most of the form is auto-generated by Django, certain fields can be overridden in templates, such as changing "justification" to "reason" for a change. Chris also highlighted the flexibility of keeping logic in templates, noting that while some community-friendly changes might be worth porting back to views, it's easier to maintain logic in templates for minor adjustments.
#### HPC Account Management Plugin Demo
Chris demonstrated a plugin for managing HPC accounts, which queries Active Directory to check user access and redirects users without accounts to a sign-up form. He explained that the plugin installation uses pip, with configuration changes made through URL configurations. Jay and John Prewitt discussed the structure of HPC groups, with Jay mentioning a planned migration to a one-to-one relationship between groups and projects. Andrew inquired about the challenges faced while building plugins, with Chris highlighting the difficulty of integrating with URL configurations.
Template Management and Integration Challenges
The team discussed challenges with template management and integration in their project. Chris highlighted the need to modify core project files for plugin integration, which could be simplified with a pip install option. John LaGrone suggested splitting large templates into smaller, manageable pieces to make it easier to override specific sections without affecting the entire template. The group also discussed the possibility of implementing role-based overlays and customizable templates for different user roles. Chris mentioned that Django 6 introduces template partials, which could potentially be leveraged to address these issues.
#### HTMX Implementation and Django Refactoring
The team discussed the implementation of HTMX in Coldfront, with Andrew highlighting its potential for enhancing the UI through partial updates and its compatibility with Django. John LaGrone suggested a long-term goal of refactoring Django views to use APIs for substantive actions, which Cecilia supported, noting that some logic has already been moved from views to models. They agreed on a gradual approach to this refactoring, identifying low-hanging fruit and addressing it in pull requests as opportunities arise.
#### Notification Center and Git Workflow
The team discussed plans for a notification center and project archival functionality. Cecilia will work on implementing a project.archive function and initial steps for the notification center. Chris suggested exploring the relationship between the API and Django queue tasks, proposing a higher-level API that could be pulled into tasks as needed. John LaGrone shared his previous work on a notification center to consolidate notifications for users with multiple projects. The team agreed on a new Git workflow, with "main" as the stable version and "develop" for new features and architectural changes. Andrew mentioned starting preliminary work on the next version of Cold Front, focusing on a new Django app to restructure logic and improve modularity. The team discussed the importance of maintaining backward compatibility for 1.1.x releases while allowing for invasive changes in the 2.0 release.

## 1/29/2026 Meeting Summary

Group decided to start creating and sharing more detailed meeting summaries to document the discussion, and share with the broader community.

## 1/15/2026 Meeting Summary

## 12/18/2025 Meeting Summary

## 12/4/2025 Meeting Summary

## 11/20/2025 Meeting Summary

## 11/06/2025 Meeting Summary

## 10/23/2026 Meeting Summary

## 10/09/2026 Meeting Summary

* First meeting of the working group