# Side Quest (Budibase Backup)

Backup archive and setup notes for the **Side quest** app built in **Budibase**.

> **Note:** Budibase stores apps as workspace export archives rather than raw source code. This repository holds the `.tar.gz` workspace backup file so it can be archived and re-imported later.

## Backup File
- **File:** `Default workspace-export-1798559346678.tar.gz`
- **Exported from:** Budibase v4.6.0 (latest published workspace)

## App Structure & Routes
| Screen Route | Purpose |
| :--- | :--- |
| `/` | **My quests** home screen displaying quest cards and a **+ New quest** button |
| `/quests/new` | Form to create a new quest |
| `/quests/edit/:id` | Form to update or delete an existing quest (redirects back to `/` on Save/Delete) |

## Data Structure (`quests` Table)
- `title` — Quest name
- `XP` — Experience points awarded
- `Category` — Quest category
- `Status` — Current quest status
- `Deadline` — Target completion date

## How to Restore in Budibase
1. Open your Budibase workspace and go to **Settings → General**.
2. Scroll down to the **Import** section and click **Import workspace**.
3. Upload the `.tar.gz` file from this repository and confirm.
4. Click **Publish** to make the restored app live.
