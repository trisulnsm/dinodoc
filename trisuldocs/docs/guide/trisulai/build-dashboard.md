---
title: Build a dashboard with Trisul AI
sidebar_label: Build a dashboard
description: Describe a dashboard in plain language, check the layout preview, and install it in WebTrisul.
---

# Build a dashboard with Trisul AI

Describe the dashboard you want. Trisul AI checks the live counter groups and keys, generates the dashboard package and shows a layout preview. Nothing is installed until you click **Install dashboard**. You don't need to know counter group names or module settings.

**Before you begin:** Trisul AI is [set up](./setup), and you've selected the context the dashboard is for.

## Steps

1. Open the **Trisul AI** page and describe the dashboard:

   ~~~text
   create a network overview dashboard
   ~~~

2. Read the layout preview in the reply. Check each module and the data behind it for issues or mistakes.

   <!-- TODO(verify): add a screenshot of the current layout preview with its buttons. The old img/dashboard-plan.png and img/dashboard-generated.png show the earlier plan-and-reply-ok flow. -->

3. Use the buttons under the reply:

   | Button | What it does |
   | --- | --- |
   | **Preview dashboard** | Opens a preview without installing the dashboard. |
   | **Download dashboard JSON** | Saves the dashboard package file. |
   | **Install dashboard** | Installs the dashboard in WebTrisul. |
   | **View dashboard** | Opens the installed dashboard. |

4. If the preview is correct, click **Install dashboard**, then **View dashboard**.

The dashboard belongs to the context you opened the chat from.

![The generated Network Overview dashboard](./img/dashboard-result.png)

Use **Time window** and **Topper count** at the top right of the dashboard to change the period and the number of items shown.

## Add a module that needs new data

If a module needs data that no counter group collects yet, Trisul AI says so and proposes a new counter group.

For example, "add a module to show data in three dimension with apps, hosts and protocol in tree format" needs a three-way crosskey. Trisul AI found only two-way crosskeys such as **Hosts_X_Apps**, so it proposed a new crosskey counter group, **Apps_X_Hosts_X_Protocol**, with its settings. After you reply `ok`, it creates the counter group and adds the module.

:::note
After Trisul AI creates the counter group, restart the context manually (**Admin Tasks → Start/Stop Tasks**). The new counter group collects data only after the restart, so the module stays empty until then.
:::

## Related

- [Create a counter group with Trisul AI](./create-countergroup)
- Build a dashboard by hand: [Create dashboards](/docs/guide/ug/ui/create_dashboards)
