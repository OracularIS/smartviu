# Version 2026.2.0.0 – Detail Actions, Display Order & SmartViu Maintenance

## Release Notes

- **Detail Actions** – Detail reports can now have their own action buttons, which run on the selected detail row.
- **Detail Hyperlinks** – Hyperlinks now work on detail grid columns as well as the main grid.
- **Display Order** – Reports, details and actions can now be put in order, and SmartViu shows them in that order.
- **SmartViu Maintenance** – **Command Maintenance** is renamed to **SmartViu Maintenance** and has its own role.
- **Menu Access by Role** – SmartViu and SmartViu Maintenance now show in the menu only to users with their role.
- **Related Items Tabs** – A report's details, actions and hyperlinks are now managed in tabs on its edit page.
- **Delete Includes Related Items** – Deleting a report also deletes its related items, which are listed in the confirmation.
- **Format Improvements** – The **Format** button now lays out MOCA and SQL like the MOCA client.
- **Bug Fixes** – Fixes for formatting, action button labels and role handling, plus general cleanup.

## SmartViu Maintenance now requires its own role

Access to **SmartViu Maintenance** is now controlled by a new role, `USR_SMARTVIU_MNT` (**SmartViu Maintenance**). The upgrade creates the role but does not assign it to any users.

**Action required after upgrading:** assign `USR_SMARTVIU_MNT` to each user who creates, edits or deletes SmartViu reports. Those users should also have `USR_SMARTVIU` (**SmartViu**) so they can see SmartViu in the menu. Without the new role, **SmartViu Maintenance** will not appear in their menu.

Users who only view reports need `USR_SMARTVIU` and do not need the new role.
