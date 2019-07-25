## Checking a Users Permissions are Sufficient to Install the Collector

1. In the Azure Console, go to the the Subscriptions Pane.
1. Select the subscription in which the collector is installed.
1. Select "Access Control (IAM)"
1. Search for the user that installed the collector. The user should have the "Owner" role.

If the user does not have the "Owner" role, then you'll need to add the role for the collector to work.

## Adding the "Owner" role to a user.

1. In the subscription's IAM pane (see above on how to get there), click the "Add" button. Select "Add role assignment"
1. Under "role" select "Owner"
1. Under "assign access to", select the subscription in which the collector is installed (if it's not already selected).
1. Under "Select" select the user that installed the collector.
1. Click "save".

Check that the role has been successfully assigned.
