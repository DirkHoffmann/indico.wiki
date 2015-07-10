# User management

## Un-merging users

A merge operation is usually destructive - meaning that once data is joined together, it's impossible to recreate the old users without having access to e.g. a backup. This is why we try to avoid mistakes as much as possible - keeping track of changes with be impractical, and recovering info is very hard.

Here is an example script that can be used to recover an identity:

```python
# Both servers need this

original = User.get(59212)
merged = User.get(11325)

#############################

# From backup

backup_data = {
    'secondary_emails': original.secondary_emails,
    'link_ids': {link.id for link in original.linked_objects},
    'attachment_principals': {principal.id for principal in original.in_attachment_acls},
    'folder_principals': {principal.id for principal in original.in_attachment_folder_acls},
    'favorite_users': set(original.favorite_users),
    'favorite_categories': set(original.favorite_categories),
    'target_favorite_users': {user.id for user in merged.favorite_users},
    'target_favorite_categories': {user.id for user in merged.favorite_categories},
    'first_name': original.first_name,
    'last_name': original.last_name,
    'affiliation': original.affiliation,
    'telephone': original.telephone
}

#############################

# In target server

db.session.delete(UserEmail.find_one(email=original.email, user=merged))

# otherwise we'll have a constraint violation when we try to "undelete"
# the user (duplicate e-mail)
db.session.flush()

# remove original e-mails from the merged user
for email in backup_data['secondary_emails']:
    UserEmail.find(email=email).update({
        UserEmail.user_id: original.id
    })

# we've bulk-modified emails above. Let's play safe.
db.session.expire_all()

# set user to non-deleted and non-merged
original.is_deleted = False
original.merged_into_user = None

original.first_name = backup_data['first_name']
original.last_name = backup_data['last_name']
original.affiliation = backup_data['affiliation']
original.telephone = backup_data['telephone']

for link_id in backup_data['link_ids']:
    link = UserLink.get(link_id)
    if link:
        link.user_id = original.id
    else:
        print "Warning: link {} doesn't exist".format(link_id)

for principal in backup_data['attachment_principals'] | backup_data['folder_principals']:
    principal.user_id = original.id

original.favorite_users |= {User.get(user_id) for user_id in backup_data['favorite_users']}

# let's assume the merged user hasn't meanwhile added to their favourite list
# a user that was already in the original user's favourites
for user in merged.favorite_users:
    if user.id in backup_data['favorite_users'] and user.id not in backup_data['target_favorite_users']:
        merged.favorite_users.remove(user)

original.favorite_categories |= {Category.get(categ_id) for categ_id in backup_data['favorite_categories']}

# same assumption as for Users
for category in merged.favorite_categories:
    if category.id in backup_data['favorite_categories'] and category.id not in backup_data['target_favorite_users']:
        merged.favorite_categories.remove(category)

# Don't forget to handle admin-related ACLS if the user is an admin!

```