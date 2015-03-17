Easy Updates Manager has some features that are friendly to developers.

## Exclude Users

If you are working on a client site, and would like to disable updates, but exclude one or two users, you may do this on the **Advanced** tab.

When you are on Multisite, you can only select Network Admins to exclude.

On Single Site, however, it's hard to predict which role you would like to use.  The default role is administrator.

If you have created a new role, such as developer, you can use a filter to query just those users.

### Filter:  mpsum_admin_role

Here's an example of returning the role of **developer**.

```php
add_filter( 'mpsum_admin_role', 'unique_prefix_return_mpsum_role' );
function unique_prefix_return_mpsum_role( $role ) {
	return 'developer';	
}
```