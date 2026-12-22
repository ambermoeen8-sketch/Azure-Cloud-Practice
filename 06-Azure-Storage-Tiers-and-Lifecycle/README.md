# Azure Blob Storage Access Tiers and Lifecycle Management

## 1. Objective

The objective of this practical is to understand Azure Blob Storage access tiers and configure lifecycle management rules to reduce storage costs.

## 2. What are Azure Blob Storage Access Tiers?

Azure Blob Storage provides different access tiers based on how frequently data is accessed.

Access tiers help organizations optimize storage costs according to their data usage.

## 3. Types of Access Tiers

| Access Tier | Usage | Description |
|---|---|---|
| Hot | Frequently accessed data | Suitable for active files and applications. |
| Cool | Infrequently accessed data | Suitable for backups and older files that are occasionally accessed. |
| Cold | Rarely accessed data | Suitable for data that is accessed very rarely. |
| Archive | Long-term storage | Suitable for data that must be retained but is rarely accessed. Retrieval requires rehydration and can take time. |

**Important:** Cool, Cold, and Archive tiers can have minimum storage duration requirements and early-deletion charges. Archive data is offline and cannot be read immediately.

## 4. Why Do We Use Access Tiers?

Access tiers help organizations:

- Reduce storage expenses.
- Store frequently used data in the Hot tier.
- Move older files to cheaper storage tiers.
- Keep long-term backup data in Archive.
- Optimize cloud storage costs.

## 5. Lifecycle Management in Azure

Lifecycle Management automatically moves or deletes blobs based on predefined conditions.

For example:

- After 30 days, move data to Cool.
- After 90 days, move data to Cold.
- After 180 days, move data to Archive.
- After 365 days, delete data if it is no longer required.

These are example policy values, not mandatory Azure defaults.

## 6. Configure Lifecycle Management Using Azure Portal

### Step 1: Open Storage Account

1. Sign in to the Azure Portal.
2. Search for **Storage accounts**.
3. Open the storage account used in the practical.

### Step 2: Open Lifecycle Management

1. In the storage account menu, find **Data management**.
2. Select **Lifecycle management**.
3. Open the **List view** or rules section.
4. Select **Add a rule**.

### Step 3: Configure Rule Details

1. Enter a meaningful rule name, such as `blob-lifecycle-policy`.
2. Select the rule scope, such as applying it to all blobs or a selected container.
3. Configure the conditions based on the number of days since the last modification.

### Step 4: Configure Actions

Choose the actions required for your data.

Example policy:

| Condition | Action |
|---|---|
| Last modified more than 30 days ago | Move to Cool |
| Last modified more than 90 days ago | Move to Cold |
| Last modified more than 180 days ago | Move to Archive |
| Last modified more than 365 days ago | Delete |

Configure supported actions and conditions in the Azure Portal.

### Step 5: Review and Save

1. Review the lifecycle rule.
2. Check the selected scope and conditions.
3. Select **Add** or **Save**.
4. Verify that the rule appears in the lifecycle management rules list.

## 7. Important Considerations

- Lifecycle policies run automatically; changes may not happen immediately.
- Archive blobs
