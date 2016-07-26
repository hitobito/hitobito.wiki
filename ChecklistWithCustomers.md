This is a general Checklist, that helps us throughout the projects to make clear what we have to figure out, what things we need to know / communicate...

## On project-start:

- [ ] Inform how we work with the backlog on github. (Self registration)
- [ ] Set up 2 to 3 initial workshops for basic-package (two for less complex / centrally organized orgs, three for more complex organisations).
- [ ] A list of e-mail-addresses of people who should get access to the integration environment, put this info into a ticket.

## Basic package:

- [ ] Explain possibilities with custom attributes on people and groups
- [ ] Define the URL of the live system (usually a subdomain like db.jubla.ch, important this subdomain will be the recipient for mailinglists).
- [ ] Client should do the DNS Entries
- [ ] Client orders SSL certificate
- [ ] First Org Workshop (Client shows structures of organizations, explains the roles and the access rights).
- [ ] Describe the [group-role-structure](Groups-and-Roles)
- [ ] Second Org Workshop (We show to client how we would structure it).
- [ ] Third Org Workshop (Clarifications, control if we understood each other.
- [ ] Get list of [custom attributes](https://github.com/hitobito/hitobito/blob/master/doc/development/03_guidelines.md#checkliste-für-neue-attribute) (type, including validation rules in which exports they should be included: address list, full person list export, subscriptions export). If an attribute is a relation to another model it should be treated as a feature not an attribute.
- [ ] Courses:
  - [ ] define on which layers courses are allowed
  - [ ] Inform: Courses can be edited by people with :layer_full or :layer_and_below_full
  - [ ] Is there a Role that has to approve applications for courses (example Scharleiter @ Jubla). If we do not define such an ability, the option to request approval for course participation will not be whown.
  - [ ] What testdata should we seed: examples for courses, course-types and qualifcations-types?
- [ ] Which countries should be displayed as default or preferred countries when someone edits contact data?
- [ ] If this is a non-swiss solution, validation of postal code needs to be more tolerant.

## Milestones

- Contract Signing: Let's do it!
- Kick-Off: Roles defined / Schedule Set
- Base Package on Integration
- (Base Package on Production).
- Custom Features Development Kickoff
- Custom Features Development Review
- Custom Features Release on Production