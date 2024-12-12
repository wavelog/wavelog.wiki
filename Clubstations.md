## Clubstations

Since **Version 1.10** Wavelog has a sophisticated support for Clubstations and Special Callsign Operations. In this documentation everything will be explained. From the setup, configuration to the usage. 

> [!IMPORTANT]
> This feature replaces the Operator Callsign Popup Feature (config item: 'special callsign')
---
### Prerequisties

Before we start setting up Clubstations in Wavelog there are some informations which are important in order to understand how the Clubstations-Feature works in Wavelog.

- "Clubstations" are basically normal users in the database which have an additional flag which marks them as a Clubstation Account. This flag can only be modified by an Wavelog Administrator (user_type == 99). 
- Once created a Clubstation either Admins or "Club Officers" (we will talk about permissions in the next step) can add, remove oder edit users to this particular Clubstation. 
- These users can now "impersonate" into the club account. For example: HB9AAA has it's own personal account and can switch over to the clubstation HB9BBB.
---
### Permission levels

There are currently only two permission levels for the Clubstations. These permission levels are INDEPENDENT of the core permission levels in Wavelog. They are defined in the 'club_permissions' table for each user per club. 

#### Club Members

Members can switch into a Clubstation and log QSOs. They are not able to edit/delete QSOs which are made by another Operator and they have some other restrictions. 

#### Club Officers

Officers are like the Managers of the Clubstation. They have access like a normal Wavelog **Operator** Account (no Admin Rights for the Wavelog Installation) and can manage the Clubstation itself. They can not create completely new user accounts, this still has to be done by an Admin, but they can add existing users to a Clubstation or modifiy their permission level. Anyway a user can be Wavelog Admin and Officer for one or more clubstations at the same time.

#### Overview

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d4c1e62d-47cd-43c2-a5f4-06347fbb21f7" />  

---
### Setting up a Clubstation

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

3. After creating a new Clubstation you can click on the button for Club Permissions

<img width="217" alt="image" src="https://github.com/user-attachments/assets/725fd5e4-8bda-41ec-92ab-55c08af3e651" />

This brings you to the Club Permissions Page. This is the same view a Club Officer can access.

<img width="1330" alt="image" src="https://github.com/user-attachments/assets/189684a0-3564-4b27-8ef8-310dfc1356f6" />

Here you can add existing users to the clubstation or modify their permission level.  
Please Note: A Club Officer can not create completely new users. This still has to be done by an Administrator.

Added users have now access to the clubstation with the defined permission level

---

### Access a Clubstation

As already mentioned above clubstations are just like normal user accounts with a special flag on them (in the database). To access a clubstation you have to be at least member of the clubstation. If this already happened you can see an additional menu point in the upper right header menu. 

<img width="487" alt="image" src="https://github.com/user-attachments/assets/f6d27a15-4f64-4db8-8854-b7d34a045859" />

After hitting this button and clicking yes on the confirmation modal you entered successfully the clubstation.

<img width="487" alt="image" src="https://github.com/user-attachments/assets/f08df0d6-31d7-45e4-a9ee-71500c96902e" />

To switch back either logout and login again or use the new "Switch back to XY" button just above the logout button.

---

### API Keys and Radios

Each user which switched into a clubstation can have it's own API Keys and Radios. Club Members only see the API Keys and Radios they created for themselve. Club Officers see all API Keys and who created them (but others are masked). 

<img width="1259" alt="image" src="https://github.com/user-attachments/assets/e7d1f39e-58a6-423f-85fe-d8c14fb7a4cb" />

---


