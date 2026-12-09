# Search and Notification Issues

Use this guide when search results are missing or expected notifications do not appear in the sample application.

> **Sample application:** Search scope, filter behavior, notification events, and delivery channels are illustrative. Verify actual behavior with product documentation.

## Issue: Search does not return an expected task

**Possible causes**

- The search term does not match the task content.
- A filter excludes the task.
- The search is limited to a different workspace or project.
- You do not have permission to view the task.

**Try these steps**

1. Confirm that you are searching in the correct workspace or project.
2. Check the spelling of the search term.
3. Clear active filters.
4. Try a shorter or alternative search term.
5. Confirm that you have permission to view the task.
6. Ask the task owner to confirm that the task still exists and is accessible.

**Expected result:** The task appears when it matches the search scope and your access permissions.

## Issue: Search results are incomplete

1. Review any filters applied to the task list.
2. Confirm that the search scope includes the intended project.
3. Check whether the application separates active and archived items, if applicable.
4. Repeat the search with a distinctive term.
5. Contact support if expected items remain missing.

Do not assume that a task has been deleted because it does not appear in search results.

## Issue: Notification does not appear

**Possible causes**

- The event does not generate a notification.
- The notification preference is disabled.
- The notification is delivered through another channel.
- The account or workspace context is incorrect.
- Delivery is delayed or unavailable.

**Try these steps**

1. Confirm that the event should generate a notification according to the product's documentation.
2. Review the application's notification preferences.
3. Check the notification area or other configured delivery channel.
4. Confirm that you are signed in to the intended account.
5. Contact support if the notification remains missing.

## Issue: Notifications appear unexpectedly

1. Open notification preferences.
2. Review the enabled event types.
3. Identify the events generating the notifications.
4. Adjust optional preferences only when organizational policy permits.
5. Save and verify the changes.

Some notifications may be required by organization policy and may not be user-configurable.

## Information to provide to support

- Search term or event type, without including sensitive content.
- Workspace or project context.
- Date and approximate time.
- Search filters or notification settings relevant to the issue.
- Expected and observed behavior.
- Any displayed error message.

## Related information

- [Task and Data Issues](task-and-data-issues.md)
- [Connectivity and Performance](connectivity-and-performance.md)
- [Escalation and Support Requests](escalation-and-support.md)