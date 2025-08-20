# People Management in RT+

The management of 'people' within RT+ is somewhat complicated. This is the result of several design constraints when developing the model.

- A person may be a member of multiple teams
- A team may want to have members (in RT+) that aren't given access to RT+
- A team may want to have people that have access to RT+ but aren't members
- RT+ uses a 3rd party authentication system

## Key Terms

The following terms are used throughout RT+ to describe different aspects of people and team relationships:

- **active** - Active team. A *user* can have access to multiple *teams* but can only have one *active-team* at a time. They can be switched between quickly.
- **actor** - A person that performs an action.
- **invitation** - An offer extended to a specific email address to become a *user* within RT+.
- **person** - An entity that can be assigned to things, and perform actions within RT+
- **personnel** - The plural form of *person* that RT+ uses in its interface and documentation.
- **system-admin** - A *user* that is a *team-admin* of the special 'system' *team*. Grants special cross team privileges.
- **team-admin** - A *team-user* with admin privileges for that specific *team".
- **team** - The fundamental organisational unit that RT+ is built around.
- **team-invitation** - An offer extended to a specific email address to become a user of RT+ and a *team-user* of a specific *team*.
- **team-member** - A person that has a membership relationship with a specific *team*.
- **team-membership** - The membership relationship between a *person* and a *team*.
- **team-user** - A *user* that has been granted access to a specific team.
- **user** - A person who has been granted access to RT+.

## Clerk Terminology

RT+ uses a third party authentication system called [Clerk](https://clerk.com) for authentication. Clerk uses some slightly different terminology that may sometimes bleed through.

- **Active Organization** - Clerk's mechanism to switch between *Organizations*
- **User** - An authenticated account in Clerk's system
- **Organization** - Clerk's equivalent of a team/company structure
- **Organization Invitation** - An invitation to a specific *Organization*.
- **Organization Member** - A Clerk user who belongs to a Clerk organization

## Unique Identification
RT+ uniquely identifies *personnel* by email address. People are not allowed to share an email address and a person can only have one.

## Creating entites

### Team Member

1. A *team-admin* navigates to the Team Members page (_Team > Members_).
2. The *team-admin* clicks on the [`PlusIcon`](https://lucide.dev/icons/plus) to open the New Team Member page.
3. The *team-admin* enters a name, and email then clicks `Create`.
4. 
    - If there is already a *team-member* with that email address, an error will appear.
    - If there is already a *person* with that email address, a *team-membership* will be created linking the existing *person* and *active-team*. The provided name will be discarded.
    - Otherwise a *person* will be created with the provided name and email address. A *team-membership* will be created linking the new *person* with the *active-team*.


### User
RT+ does not currently support adding *users* or *team-users* directly. Instead we support adding *team-users* using *invitations*.

1. A *team-admin* navigates to the Team Users Page (_Team > Team Admin > Invitations_).
2. The *team-admin* clicks on the [`PlusIcon`](https://lucide.dev/icons/plus) to open the New Invitation dialog.
3. The *team-admin* enters an email address and clicks `Invite`.
4. An email is sent inviting the recipient to RT+ and the *active-team*.
5. Upon clicking the `Accept Invitation` in the email:
    - If the email address is already associated with a *user*, they will be prompted to sign-in.
    - Otherwise they will be prompted to sign-up and taken through the steps to create a *user*.
6. Upon completing sign-in/sign-up they will be directed to the RT+ onboarding which will check for an existing person:
    - If a *person* exists with the email address, the *user* will be linked to that person.
    - Otherwise a new *person* will be created using the first and last name provided to Clerk.



