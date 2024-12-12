## Clubstations

Since version XXXX Wavelog has a sophisticated support for Clubstations and Special Callsign Operations. In this documentation everything will be explained. From the setup, configuration to the usage. 

> [!IMPORTANT]
> This feature replaces the Operator Callsign Popup Feature (config item: 'special callsign')

### Prerequisties

Before we start setting up Clubstations in Wavelog there are some informations which are important in order to understand how the CLubstations-Feature works in Wavelog.

- "Clubstations" are basically normal users in the database which have an additional flag which marks them as a Clubstation Account. This flag can only be modified by an Wavelog Administrator (user_type == 99). 
- Once created a Clubstation either Admins or "Club Officers" (we will talk about permissions in the next step) can add, remove oder edit users to this particular Clubstation. 
- These users can now "impersonate" into the club account. For example: HB9AAA has it's own personal account and can switch over to the clubstation HB9BBB.

### Permission levels

There are currently only two permission levels for the Clubstations. These permission levels are INDEPENDENT of the core permission levels in Wavelog. They are defined in the 'club_permissions' table for each user per club. 

#### Club Members

Members can switch into a Clubstation and log QSOs. They are not able to edit/delete QSOs which are made by another Operator and they have some other restrictions. 

#### Club Officers

Officers are like the Managers of the Clubstation. They have access like a normal Wavelog **Operator** Account (no Admin Rights for the Wavelog Installation) and can manage the Clubstation itself. They can not create completely new user accounts, this still has to be done by an Admin, but they can add existing users to a Clubstation or modifiy their permission level. Anyway a user can be Wavelog Admin and Officer for one or more clubstations at the same time.

#### Overview

[PLACE PERMISSION TABLE HERE]

### Setup a Clubstation

You have to be Wavelog Admin for this with access to the config.php

1. To enable the clubstation feature you have to edit your `config.php` and set

```
$config['special_callsign'] = true;
```

In newer installations you can find this value in `line 691`. If not you may want to update your `config.php` manually based on `config.sample.php`.
If this config item was already enabled because you used it for the old "Operator Callsign Popup" you don't have to change anything here. 
  
> [!NOTE]
> The config item `$config['sc_hide_usermenu']` is not in use anymore.

2. You now can switch over to the User Management (Admin -> User Accounts)

In case you used the earlier version if clubstation setup with the Operator Dialog you may already have an user account for the clubstation. You don't have to create a completely new one. You simply can convert this user account to a clubstation. See the button "Other Actions" for this. 

Otherwise you can now create a new Clubstation Account in the second table below the users table. 
