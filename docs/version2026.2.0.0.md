# Version 2026.2.0.0 – Detail Actions, Display Order & SmartViu Maintenance

## Release Notes

- **Detail Actions** – Detail reports can now have their own action buttons, which run with the values of the selected detail row.
- **Detail Hyperlinks** – Hyperlinks now work on detail grid columns as well as on the main grid.
- **Display Order** – Reports, details, actions and detail actions can now be put in order. The order is used in the **Reports** tree, the action buttons and the detail tabs.
- **SmartViu Maintenance** – **Command Maintenance** is renamed to **SmartViu Maintenance** and now has its own role. See **SmartViu Maintenance now requires its own role** below.
- **Menu Access by Role** – The **SmartViu** menu item now shows only to users with the **SmartViu** role (`USR_SMARTVIU`), and **SmartViu Maintenance** only to users with the **SmartViu Maintenance** role (`USR_SMARTVIU_MNT`).
- **Related Items Tabs** – The SmartViu Maintenance edit page now shows a report's **Details**, **Actions** and **Hyperlinks**, and a detail report's **Detail Actions** and **Detail Hyperlinks**, in tabs with drag and drop ordering.
- **Generated IDs** – IDs for new details, actions and hyperlinks are now generated from the main report.
- **Delete Includes Related Items** – Deleting a report also deletes its details, actions and hyperlinks, and deleting a detail report also deletes its detail actions and detail hyperlinks. The confirmation lists every related item before anything is deleted.
- **Items Without a Report** – Details, actions and hyperlinks whose report no longer exists now show in the **Command Listing**, so they can be opened or deleted.
- **Format Improvements** – The **Format** button now lays out MOCA and SQL in the same way as the MOCA client, and the syntax editor fits short windows.
- **Toolbar Order** – SmartViu Maintenance buttons are now in the order **Find**, **Save**, **Clear**, **Unassign**, **Delete**, **Help**.
- **Page Heading Fix** – The edit page heading now shows the saved description.
- **Bug Fixes** – **Format** keeps `--` comments intact, action button labels stay correct when a description contains a comma, and saving a detail, action or hyperlink keeps its own role.
- **General Bug Fixes** – Minor fixes and code cleanup.

## SmartViu Maintenance now requires its own role

Access to **SmartViu Maintenance** is now controlled by a new role, `USR_SMARTVIU_MNT` (**SmartViu Maintenance**). The upgrade creates the role but does not assign it to any users.

**Action required after upgrading:** assign `USR_SMARTVIU_MNT` to each user who creates, edits or deletes SmartViu reports. Those users should also have `USR_SMARTVIU` (**SmartViu**) so they can see SmartViu in the menu. Without the new role, **SmartViu Maintenance** will not appear in their menu.

Users who only view reports need `USR_SMARTVIU` and do not need the new role.
