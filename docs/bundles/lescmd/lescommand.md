# SmartViu Maintenance

**SmartViu Maintenance** (previously **OSSI - LES Command Maintenance**) is the screen where administrators create and maintain SmartViu reports. The key functionalities include:

- **Create**, **edit** and **delete** reports.
- Maintain a report's **Details**, **Actions** and **Hyperlinks**, and each detail's **Detail Actions** and **Detail Hyperlinks**.
- Set the **display order** of reports, details, actions and detail actions.
- **Assign** and **unassign roles** to control which users can see a report.

## Access

Open **SmartViu Maintenance** from the menu. It shows in the menu only for users with the **SmartViu Maintenance** role (`USR_SMARTVIU_MNT`), which is also needed to access the data and perform actions on this screen. These users should also have the **SmartViu** role (`USR_SMARTVIU`) so they can see SmartViu in the menu. Users who only view reports in SmartViu do not need the **SmartViu Maintenance** role.

<img src="./Attachments/Mnt_Listing.png" alt="SmartViu Maintenance" style="max-width: 50%; height: auto; margin:auto; display:block; cursor: zoom-in; border: 2px solid #000000; border-radius: 4px;" onclick="this.style.maxWidth='100%'; this.style.cursor='zoom-out';" ondblclick="this.style.maxWidth='50%'; this.style.cursor='zoom-in';">

## Screen Layout

- **Toolbar** – **Find**, **Save**, **Clear**, **Unassign** and **Help**. On the edit page **Delete** is also shown.
- **Command Listing** – The list of main reports, with **Add**, **Delete** and **Filters** buttons above the grid. Details, actions and hyperlinks whose report no longer exists are also listed, so they can be opened or deleted.
- **Edit Page** – Opens when you click **Add** or a report's **LES Command ID**. It shows the report ID as the heading, with the description and type below it, and a **Back** button to return to the listing. A main report has the tabs **Main**, **Details**, **Actions** and **Hyperlinks**, each with a count.

## Main Components

- [Add, Edit and Delete Reports](./bundles/lescmd/crudfunctionality.md)
- [Details, Actions and Hyperlinks](./bundles/lescmd/relateditems.md)
- [Display Order](./bundles/lescmd/displayorder.md)
- [LES Commands](./bundles/lescmd/writescript.md)
- [Add new Field on screen](./bundles/lescmd/addnewfield.md)
- [Drop-down MultiSelection](./bundles/lescmd/multiselection.md)
- [Assign Role for Report](./bundles/lescmd/assignrole.md)
- [Unassign Role for Report](./bundles/lescmd/unassignrole.md)
