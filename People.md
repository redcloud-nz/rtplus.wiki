# People Management in RT+

The management of 'people' within RT+ is somewhat complicated. This is the result of several design constraints when developing the model.

- A person may be a member of multiple teams
- A team may want to have members (in RT+) that aren't given access to RT+
- A team may want to have people that have access to RT+ but aren't members
- RT+ uses a 3rd party authentication system

## Key Terms

The following terms are used throughout RT+ to describe different aspects of people and team relationships:

- **actor** - A person that performs an action.
- **person** - An entity that can be assigned to things, and perform actions within RT+
- **personnel** - The plural form of *person* that RT+ uses in its interface and documentation.
- **team** - The fundamental organizational unit that RT+ is built around
- **team-member** - A person that has a membership relationship with a specific *team*.
- **team-membership** - The membership relationship between a *person* and a *team*.
- **user** - A person who has been granted access to RT+.
- **team-user** - A user that has been granted access to a specific team.

## Clerk Terminology

RT+ uses a third party authentication system called Clerk for authentication. Clerk uses some slightly different terminology that may sometimes bleed through.

- **User** - An authenticated account in Clerk's system
- **Organization** - Clerk's equivalent of a team/company structure
- **Organization Member** - A Clerk user who belongs to a Clerk organization

