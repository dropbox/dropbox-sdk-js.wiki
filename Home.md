# Global





* * *

### filesCopy(arg, arg.from_path, arg.to_path) 

Copy a file or folder to a different location in the user's Dropbox. If the
source path is a folder all its contents will be copied.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.from_path**: `String`, Path in the user's Dropbox to be copied or
moved.

**arg.to_path**: `String`, Path in the user's Dropbox that is the
destination.

**Returns**: `Object`


### filesCreateFolder(arg, arg.path) 

Create a folder at a given path.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, Path in the user's Dropbox to create.

**Returns**: `Object`


### filesDelete(arg, arg.path) 

Delete the file or folder at a given path. If the path is a folder, all its
contents will be deleted too. A successful response indicates that the file
or folder was deleted. The returned metadata will be the corresponding
FileMetadata or FolderMetadata for the item at time of deletion, and not a
DeletedMetadata object.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, Path in the user's Dropbox to delete.

**Returns**: `Object`


### filesGetMetadata(arg, arg.path, arg.include_media_info) 

Returns the metadata for a file or folder. Note: Metadata for the root folder
is unsupported.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path of a file or folder on Dropbox.

**arg.include_media_info**: `Boolean`, If true, FileMetadata.media_info is
set for photo and video.

**Returns**: `Object`


### filesListFolder(arg, arg.path, arg.recursive, arg.include_media_info, arg.include_deleted) 

Returns the contents of a folder.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to the folder you want to see the contents
of.

**arg.recursive**: `Boolean`, If true, the list folder operation will be
applied recursively to all subfolders and the response will contain contents
of all subfolders.

**arg.include_media_info**: `Boolean`, If true, FileMetadata.media_info is
set for photo and video.

**arg.include_deleted**: `Boolean`, If true, the results will include
entries for files and folders that used to exist but were deleted.

**Returns**: `Object`


### filesListFolderContinue(arg, arg.cursor) 

Once a cursor has been retrieved from list_folder, use this to paginate
through all files and retrieve updates to the folder.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, The cursor returned by your last call to
list_folder or list_folder/continue.

**Returns**: `Object`


### filesListFolderGetLatestCursor(arg, arg.path, arg.recursive, arg.include_media_info, arg.include_deleted) 

A way to quickly get a cursor for the folder's state. Unlike list_folder,
list_folder/get_latest_cursor doesn't return any entries. This endpoint is
for app which only needs to know about new files and modifications and
doesn't need to know about files that already exist in Dropbox.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to the folder you want to see the contents
of.

**arg.recursive**: `Boolean`, If true, the list folder operation will be
applied recursively to all subfolders and the response will contain contents
of all subfolders.

**arg.include_media_info**: `Boolean`, If true, FileMetadata.media_info is
set for photo and video.

**arg.include_deleted**: `Boolean`, If true, the results will include
entries for files and folders that used to exist but were deleted.

**Returns**: `Object`


### filesListFolderLongpoll(arg, arg.cursor, arg.timeout) 

A longpoll endpoint to wait for changes on an account. In conjunction with
list_folder, this call gives you a low-latency way to monitor an account for
file changes. The connection will block until there are changes available or
a timeout occurs. This endpoint is useful mostly for client-side apps. If
you're looking for server-side notifications, check out our webhooks
documentation https://www.dropbox.com/developers/reference/webhooks.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, A cursor as returned by list_folder or
list_folder/continue. Cursors retrieved by setting
ListFolderArg.include_media_info to true are not supported.

**arg.timeout**: `Number`, A timeout in seconds. The request will block for
at most this length of time, plus up to 90 seconds of random jitter added to
avoid the thundering herd problem. Care should be taken when using this
parameter, as some network infrastructure does not support long timeouts.

**Returns**: `Object`


### filesListRevisions(arg, arg.path, arg.limit) 

Return revisions of a file

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to the file you want to see the revisions
of.

**arg.limit**: `Number`, The maximum number of revision entries returned.

**Returns**: `Object`


### filesMove(arg, arg.from_path, arg.to_path) 

Move a file or folder to a different location in the user's Dropbox. If the
source path is a folder all its contents will be moved.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.from_path**: `String`, Path in the user's Dropbox to be copied or
moved.

**arg.to_path**: `String`, Path in the user's Dropbox that is the
destination.

**Returns**: `Object`


### filesPermanentlyDelete(arg, arg.path) 

Permanently delete the file or folder at a given path (see
https://www.dropbox.com/en/help/40). Note: This endpoint is only available
for Dropbox Business apps.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, Path in the user's Dropbox to delete.

**Returns**: `null`


### filesRestore(arg, arg.path, arg.rev) 

Restore a file to a specific revision

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to the file you want to restore.

**arg.rev**: `String`, The revision to restore for the file.

**Returns**: `Object`


### filesSearch(arg, arg.path, arg.query, arg.start, arg.max_results, arg.mode) 

Searches for files and folders.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path in the user's Dropbox to search. Should
probably be a folder.

**arg.query**: `String`, The string to search for. The search string is
split on spaces into multiple tokens. For file name searching, the last token
is used for prefix matching (i.e. "bat c" matches "bat cave" but not "batman
car").

**arg.start**: `Number`, The starting index within the search results (used
for paging).

**arg.max_results**: `Number`, The maximum number of search results to
return.

**arg.mode**: `Object`, The search mode (filename, filename_and_content, or
deleted_filename). Note that searching file content is only available for
Dropbox Business accounts.

**Returns**: `Object`


### sharingAddFolderMember(arg, arg.shared_folder_id, arg.members, arg.quiet, arg.custom_message) 

Allows an owner or editor (if the ACL update policy allows) of a shared
folder to add another member. For the new member to get access to all the
functionality for this folder, you will need to call mount_folder on their
behalf. Apps must have full Dropbox access to use this endpoint. Warning:
This endpoint is in beta and is subject to minor but possibly
backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.members**: `Array`, The intended list of members to add.  Added
members will receive invites to join the shared folder.

**arg.quiet**: `Boolean`, Whether added members should be notified via email
and device notifications of their invite.

**arg.custom_message**: `String | null`, Optional message to display to added
members in their invitation.

**Returns**: `null`


### sharingCheckJobStatus(arg, arg.async_job_id) 

Returns the status of an asynchronous job. Apps must have full Dropbox access
to use this endpoint. Warning: This endpoint is in beta and is subject to
minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.async_job_id**: `String`, Id of the asynchronous job. This is the
value of a response returned from the method that launched the job.

**Returns**: `Object`


### sharingCheckShareJobStatus(arg, arg.async_job_id) 

Returns the status of an asynchronous job for sharing a folder. Apps must
have full Dropbox access to use this endpoint. Warning: This endpoint is in
beta and is subject to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.async_job_id**: `String`, Id of the asynchronous job. This is the
value of a response returned from the method that launched the job.

**Returns**: `Object`


### sharingCreateSharedLink(arg, arg.path, arg.short_url, arg.pending_upload) 

Create a shared link. If a shared link already exists for the given path,
that link is returned. Note that in the returned PathLinkMetadata, the
PathLinkMetadata.url field is the shortened URL if
CreateSharedLinkArg.short_url argument is set to true. Previously, it was
technically possible to break a shared link by moving or renaming the
corresponding file or folder. In the future, this will no longer be the case,
so your app shouldn't rely on this behavior. Instead, if your app needs to
revoke a shared link, use revoke_shared_link.

Deprecated: true

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to share.

**arg.short_url**: `Boolean`, Whether to return a shortened URL.

**arg.pending_upload**: `Object | null`, If it's okay to share a path that
does not yet exist, set this to either PendingUploadMode.file or
PendingUploadMode.folder to indicate whether to assume it's a file or folder.

**Returns**: `Object`


### sharingCreateSharedLinkWithSettings(arg, arg.path, arg.settings) 

Create a shared link with custom settings. If no settings are given then the
default visibility is RequestedVisibility.public (The resolved visibility,
though, may depend on other aspects such as team and shared folder settings).

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to be shared by the shared link

**arg.settings**: `Object | null`, The requested settings for the newly
created shared link

**Returns**: `Object`


### sharingGetFolderMetadata(arg, arg.shared_folder_id, arg.actions) 

Returns shared folder metadata by its folder ID. Apps must have full Dropbox
access to use this endpoint. Warning: This endpoint is in beta and is subject
to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.actions**: `Array | null`, Folder actions to query.

**Returns**: `Object`


### sharingGetSharedLinkMetadata(arg, arg.url, arg.path, arg.link_password) 

Get the shared link's metadata.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.url**: `String`, URL of the shared link.

**arg.path**: `String | null`, If the shared link is to a folder, this
parameter can be used to retrieve the metadata for a specific file or
sub-folder in this folder. A relative path should be used.

**arg.link_password**: `String | null`, If the shared link has a password,
this parameter can be used.

**Returns**: `Object`


### sharingGetSharedLinks(arg, arg.path) 

Returns a list of LinkMetadata objects for this user, including collection
links. If no path is given or the path is empty, returns a list of all shared
links for the current user, including collection links. If a non-empty path
is given, returns a list of all shared links that allow access to the given
path.  Collection links are never returned in this case. Note that the url
field in the response is never the shortened URL.

Deprecated: true

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String | null`, See get_shared_links description.

**Returns**: `Object`


### sharingListFolderMembers(arg, arg.shared_folder_id, arg.actions, arg.limit) 

Returns shared folder membership by its folder ID. Apps must have full
Dropbox access to use this endpoint. Warning: This endpoint is in beta and is
subject to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.actions**: `Array | null`, Member actions to query.

**arg.limit**: `Number`, The maximum number of results that include members,
groups and invitees to return per request.

**Returns**: `Object`


### sharingListFolderMembersContinue(arg, arg.cursor) 

Once a cursor has been retrieved from list_folder_members, use this to
paginate through all shared folder members. Apps must have full Dropbox
access to use this endpoint. Warning: This endpoint is in beta and is subject
to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, The cursor returned by your last call to
list_folder_members or list_folder_members/continue.

**Returns**: `Object`


### sharingListFolders(arg, arg.limit, arg.actions) 

Return the list of all shared folders the current user has access to. Apps
must have full Dropbox access to use this endpoint. Warning: This endpoint is
in beta and is subject to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.limit**: `Number`, The maximum number of results to return per
request.

**arg.actions**: `Array | null`, Folder actions to query.

**Returns**: `Object`


### sharingListFoldersContinue(arg, arg.cursor) 

Once a cursor has been retrieved from list_folders, use this to paginate
through all shared folders. The cursor must come from a previous call to
list_folders or list_folders/continue. Apps must have full Dropbox access to
use this endpoint. Warning: This endpoint is in beta and is subject to minor
but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, The cursor returned by the previous API call
specified in the endpoint description.

**Returns**: `Object`


### sharingListMountableFolders(arg, arg.limit, arg.actions) 

Return the list of all shared folders the current user can mount or unmount.
Apps must have full Dropbox access to use this endpoint.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.limit**: `Number`, The maximum number of results to return per
request.

**arg.actions**: `Array | null`, Folder actions to query.

**Returns**: `Object`


### sharingListMountableFoldersContinue(arg, arg.cursor) 

Once a cursor has been retrieved from list_mountable_folders, use this to
paginate through all mountable shared folders. The cursor must come from a
previous call to list_mountable_folders or list_mountable_folders/continue.
Apps must have full Dropbox access to use this endpoint.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, The cursor returned by the previous API call
specified in the endpoint description.

**Returns**: `Object`


### sharingListSharedLinks(arg, arg.path, arg.cursor, arg.direct_only) 

List shared links of this user. If no path is given or the path is empty,
returns a list of all shared links for the current user. If a non-empty path
is given, returns a list of all shared links that allow access to the given
path - direct links to the given path and links to parent folders of the
given path. Links to parent folders can be suppressed by setting direct_only
to true.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String | null`, See list_shared_links description.

**arg.cursor**: `String | null`, The cursor returned by your last call to
list_shared_links.

**arg.direct_only**: `Boolean | null`, See list_shared_links description.

**Returns**: `Object`


### sharingModifySharedLinkSettings(arg, arg.url, arg.settings) 

Modify the shared link's settings. If the requested visibility conflict with
the shared links policy of the team or the shared folder (in case the linked
file is part of a shared folder) then the LinkPermissions.resolved_visibility
of the returned SharedLinkMetadata will reflect the actual visibility of the
shared link and the LinkPermissions.requested_visibility will reflect the
requested visibility.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.url**: `String`, URL of the shared link to change its settings

**arg.settings**: `Object`, Set of settings for the shared link.

**Returns**: `Object`


### sharingMountFolder(arg, arg.shared_folder_id) 

The current user mounts the designated folder. Mount a shared folder for a
user after they have been added as a member. Once mounted, the shared folder
will appear in their Dropbox. Apps must have full Dropbox access to use this
endpoint. Warning: This endpoint is in beta and is subject to minor but
possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID of the shared folder to mount.

**Returns**: `Object`


### sharingRelinquishFolderMembership(arg, arg.shared_folder_id) 

The current user relinquishes their membership in the designated shared
folder and will no longer have access to the folder.  A folder owner cannot
relinquish membership in their own folder. Apps must have full Dropbox access
to use this endpoint. Warning: This endpoint is in beta and is subject to
minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**Returns**: `null`


### sharingRemoveFolderMember(arg, arg.shared_folder_id, arg.member, arg.leave_a_copy) 

Allows an owner or editor (if the ACL update policy allows) of a shared
folder to remove another member. Apps must have full Dropbox access to use
this endpoint. Warning: This endpoint is in beta and is subject to minor but
possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.member**: `Object`, The member to remove from the folder.

**arg.leave_a_copy**: `Boolean`, If true, the removed user will keep their
copy of the folder after it's unshared, assuming it was mounted. Otherwise,
it will be removed from their Dropbox. Also, this must be set to false when
kicking a group.

**Returns**: `Object`


### sharingRevokeSharedLink(arg, arg.url) 

Revoke a shared link. Note that even after revoking a shared link to a file,
the file may be accessible if there are shared links leading to any of the
file parent folders. To list all shared links that enable access to a
specific file, you can use the list_shared_links with the file as the
ListSharedLinksArg.path argument.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.url**: `String`, URL of the shared link.

**Returns**: `null`


### sharingShareFolder(arg, arg.path, arg.member_policy, arg.acl_update_policy, arg.shared_link_policy, arg.force_async) 

Share a folder with collaborators. Most sharing will be completed
synchronously. Large folders will be completed asynchronously. To make
testing the async case repeatable, set `ShareFolderArg.force_async`. If a
ShareFolderLaunch.async_job_id is returned, you'll need to call
check_share_job_status until the action completes to get the metadata for the
folder. Apps must have full Dropbox access to use this endpoint. Warning:
This endpoint is in beta and is subject to minor but possibly
backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.path**: `String`, The path to the folder to share. If it does not
exist, then a new one is created.

**arg.member_policy**: `Object`, Who can be a member of this shared folder.
Only applicable if the current user is on a team.

**arg.acl_update_policy**: `Object`, Who can add and remove members of this
shared folder.

**arg.shared_link_policy**: `Object`, The policy to apply to shared links
created for content inside this shared folder.  The current user must be on a
team to set this policy to SharedLinkPolicy.members.

**arg.force_async**: `Boolean`, Whether to force the share to happen
asynchronously.

**Returns**: `Object`


### sharingTransferFolder(arg, arg.shared_folder_id, arg.to_dropbox_id) 

Transfer ownership of a shared folder to a member of the shared folder. User
must have AccessLevel.owner access to the shared folder to perform a
transfer. Apps must have full Dropbox access to use this endpoint. Warning:
This endpoint is in beta and is subject to minor but possibly
backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.to_dropbox_id**: `String`, A account or team member ID to transfer
ownership to.

**Returns**: `null`


### sharingUnmountFolder(arg, arg.shared_folder_id) 

The current user unmounts the designated folder. They can re-mount the folder
at a later time using mount_folder. Apps must have full Dropbox access to use
this endpoint. Warning: This endpoint is in beta and is subject to minor but
possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**Returns**: `null`


### sharingUnshareFolder(arg, arg.shared_folder_id, arg.leave_a_copy) 

Allows a shared folder owner to unshare the folder. You'll need to call
check_job_status to determine if the action has completed successfully. Apps
must have full Dropbox access to use this endpoint. Warning: This endpoint is
in beta and is subject to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.leave_a_copy**: `Boolean`, If true, members of this shared folder will
get a copy of this folder after it's unshared. Otherwise, it will be removed
from their Dropbox. The current user, who is an owner, will always retain
their copy.

**Returns**: `Object`


### sharingUpdateFolderMember(arg, arg.shared_folder_id, arg.member, arg.access_level) 

Allows an owner or editor of a shared folder to update another member's
permissions. Apps must have full Dropbox access to use this endpoint.
Warning: This endpoint is in beta and is subject to minor but possibly
backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.member**: `Object`, The member of the shared folder to update.  Only
the MemberSelector.dropbox_id may be set at this time.

**arg.access_level**: `Object`, The new access level for member.
AccessLevel.owner is disallowed.

**Returns**: `null`


### sharingUpdateFolderPolicy(arg, arg.shared_folder_id, arg.member_policy, arg.acl_update_policy, arg.shared_link_policy) 

Update the sharing policies for a shared folder. User must have
AccessLevel.owner access to the shared folder to update its policies. Apps
must have full Dropbox access to use this endpoint. Warning: This endpoint is
in beta and is subject to minor but possibly backwards-incompatible changes.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.shared_folder_id**: `String`, The ID for the shared folder.

**arg.member_policy**: `Object | null`, Who can be a member of this shared
folder. Only applicable if the current user is on a team.

**arg.acl_update_policy**: `Object | null`, Who can add and remove members of
this shared folder.

**arg.shared_link_policy**: `Object | null`, The policy to apply to shared
links created for content inside this shared folder. The current user must be
on a team to set this policy to SharedLinkPolicy.members.

**Returns**: `Object`


### teamDevicesListMemberDevices(arg, arg.team_member_id, arg.include_web_sessions, arg.include_desktop_clients, arg.include_mobile_clients) 

List all device sessions of a team's member.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.team_member_id**: `String`, The team's member id

**arg.include_web_sessions**: `Boolean`, Whether to list web sessions of the
team's member

**arg.include_desktop_clients**: `Boolean`, Whether to list linked desktop
devices of the team's member

**arg.include_mobile_clients**: `Boolean`, Whether to list linked mobile
devices of the team's member

**Returns**: `Object`


### teamDevicesListTeamDevices(arg, arg.cursor, arg.include_web_sessions, arg.include_desktop_clients, arg.include_mobile_clients) 

List all device sessions of a team.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String | null`, At the first call to the
devices/list_team_devices the cursor shouldn't be passed. Then, if the result
of the call includes a cursor, the following requests should include the
received cursors in order to receive the next sub list of team devices

**arg.include_web_sessions**: `Boolean`, Whether to list web sessions of the
team members

**arg.include_desktop_clients**: `Boolean`, Whether to list desktop clients
of the team members

**arg.include_mobile_clients**: `Boolean`, Whether to list mobile clients of
the team members

**Returns**: `Object`


### teamDevicesRevokeDeviceSession(arg, arg.web_session, arg.desktop_client, arg.mobile_client) 

Revoke a device session of a team's member

**Parameters**

**arg**: `Object`, The request parameters.

**arg.web_session**: `Object`, End an active session

**arg.desktop_client**: `Object`, Unlink a linked desktop device

**arg.mobile_client**: `Object`, Unlink a linked mobile device

**Returns**: `null`


### teamDevicesRevokeDeviceSessionBatch(arg, arg.revoke_devices) 

Revoke a list of device sessions of team members

**Parameters**

**arg**: `Object`, The request parameters.

**arg.revoke_devices**: `Array`, Revoke a list of device sessions of team members

**Returns**: `Object`


### teamGetInfo(arg) 

Retrieves information about a team.

**Parameters**

**arg**: `null`, The request parameters.

**Returns**: `Object`


### teamGroupsCreate(arg, arg.group_name, arg.group_external_id) 

Creates a new, empty group, with a requested name. Permission : Team member
management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group_name**: `String`, Group name.

**arg.group_external_id**: `String | null`, Optional argument. The creator of
a team can associate an arbitrary external ID to the group.

**Returns**: `Object`


### teamGroupsDelete(arg, arg.group_id, arg.group_external_id) 

Deletes a group. The group is deleted immediately. However the revoking of
group-owned resources may take additional time. Use the groups/job_status/get
to determine whether this process has completed. Permission : Team member
management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group_id**: `String`, Group ID.

**arg.group_external_id**: `String`, External ID of the group.

**Returns**: `Object`


### teamGroupsGetInfo(arg, arg.group_ids, arg.group_external_ids) 

Retrieves information about one or more groups. Permission : Team Information

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group_ids**: `Array`, List of group IDs.

**arg.group_external_ids**: `Array`, List of external IDs of groups.

**Returns**: `Object`


### teamGroupsJobStatusGet(arg, arg.async_job_id) 

Once an async_job_id is returned from groups/delete, groups/members/add , or
groups/members/remove use this method to poll the status of granting/revoking
group members' access to group-owned resources. Permission : Team member
management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.async_job_id**: `String`, Id of the asynchronous job. This is the
value of a response returned from the method that launched the job.

**Returns**: `Object`


### teamGroupsList(arg, arg.limit) 

Lists groups on a team. Permission : Team Information

**Parameters**

**arg**: `Object`, The request parameters.

**arg.limit**: `Number`, Number of results to return per call.

**Returns**: `Object`


### teamGroupsListContinue(arg, arg.cursor) 

Once a cursor has been retrieved from groups/list, use this to paginate
through all groups. Permission : Team information

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, Indicates from what point to get the next set of
groups.

**Returns**: `Object`


### teamGroupsMembersAdd(arg, arg.group, arg.members) 

Adds members to a group. The members are added immediately. However the
granting of group-owned resources may take additional time. Use the
groups/job_status/get to determine whether this process has completed.
Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group**: `Object`, Group to which users will be added.

**arg.members**: `Array`, List of users to be added to the group.

**Returns**: `Object`


### teamGroupsMembersRemove(arg, arg.group, arg.users) 

Removes members from a group. The members are removed immediately. However
the revoking of group-owned resources may take additional time. Use the
groups/job_status/get to determine whether this process has completed.
Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group**: `Object`, Removes members from a group. The members are removed immediately. However
the revoking of group-owned resources may take additional time. Use the
groups/job_status/get to determine whether this process has completed.
Permission : Team member management

**arg.users**: `Array`, Removes members from a group. The members are removed immediately. However
the revoking of group-owned resources may take additional time. Use the
groups/job_status/get to determine whether this process has completed.
Permission : Team member management

**Returns**: `Object`


### teamGroupsMembersSetAccessType(arg, arg.group, arg.user, arg.access_type) 

Sets a member's access type in a group. Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group**: `Object`, Specify a group.

**arg.user**: `Object`, Identity of a user that is a member of group.

**arg.access_type**: `Object`, New group access type the user will have.

**Returns**: `Object`


### teamGroupsUpdate(arg, arg.group, arg.new_group_name, arg.new_group_external_id) 

Updates a group's name and/or external ID. Permission : Team member
management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.group**: `Object`, Specify a group.

**arg.new_group_name**: `String | null`, Optional argument. Set group name to
this if provided.

**arg.new_group_external_id**: `String | null`, Optional argument. New group
external ID. If the argument is None, the group's external_id won't be
updated. If the argument is empty string, the group's external id will be
cleared.

**Returns**: `Object`


### teamLinkedAppsListMemberLinkedApps(arg, arg.team_member_id) 

List all linked applications of the team member. Note, this endpoint doesn't
list any team-linked applications.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.team_member_id**: `String`, The team member id

**Returns**: `Object`


### teamLinkedAppsListTeamLinkedApps(arg, arg.cursor) 

List all applications linked to the team members' accounts. Note, this
endpoint doesn't list any team-linked applications.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String | null`, At the first call to the
linked_apps/list_team_linked_apps the cursor shouldn't be passed. Then, if
the result of the call includes a cursor, the following requests should
include the received cursors in order to receive the next sub list of the
team applications

**Returns**: `Object`


### teamLinkedAppsRevokeLinkedApp(arg, arg.app_id, arg.team_member_id, arg.keep_app_folder) 

Revoke a linked application of the team member

**Parameters**

**arg**: `Object`, The request parameters.

**arg.app_id**: `String`, The application's unique id

**arg.team_member_id**: `String`, The unique id of the member owning the
device

**arg.keep_app_folder**: `Boolean`, Whether to keep the application
dedicated folder (in case the application uses  one)

**Returns**: `null`


### teamLinkedAppsRevokeLinkedAppBatch(arg, arg.revoke_linked_app) 

Revoke a list of linked applications of the team members

**Parameters**

**arg**: `Object`, The request parameters.

**arg.revoke_linked_app**: `Array`, Revoke a list of linked applications of the team members

**Returns**: `Object`


### teamMembersAdd(arg, arg.new_members, arg.force_async) 

Adds members to a team. Permission : Team member management A maximum of 20
members can be specified in a single call. If no Dropbox account exists with
the email address specified, a new Dropbox account will be created with the
given email address, and that account will be invited to the team. If a
personal Dropbox account exists with the email address specified in the call,
this call will create a placeholder Dropbox account for the user on the team
and send an email inviting the user to migrate their existing personal
account onto the team. Team member management apps are required to set an
initial given_name and surname for a user to use in the team invitation and
for 'Perform as team member' actions taken on the user before they become
'active'.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.new_members**: `Array`, Details of new members to be added to the
team.

**arg.force_async**: `Boolean`, Whether to force the add to happen
asynchronously.

**Returns**: `Object`


### teamMembersAddJobStatusGet(arg, arg.async_job_id) 

Once an async_job_id is returned from members/add , use this to poll the
status of the asynchronous request. Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.async_job_id**: `String`, Id of the asynchronous job. This is the
value of a response returned from the method that launched the job.

**Returns**: `Object`


### teamMembersGetInfo(arg, arg.members) 

Returns information about multiple team members. Permission : Team
information This endpoint will return an empty member_info item, for IDs (or
emails) that cannot be matched to a valid team member.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.members**: `Array`, List of team members.

**Returns**: `Object`


### teamMembersList(arg, arg.limit) 

Lists members of a team. Permission : Team information

**Parameters**

**arg**: `Object`, The request parameters.

**arg.limit**: `Number`, Number of results to return per call.

**Returns**: `Object`


### teamMembersListContinue(arg, arg.cursor) 

Once a cursor has been retrieved from members/list, use this to paginate
through all team members. Permission : Team information

**Parameters**

**arg**: `Object`, The request parameters.

**arg.cursor**: `String`, Indicates from what point to get the next set of
members.

**Returns**: `Object`


### teamMembersRemove(arg, arg.user, arg.wipe_data, arg.transfer_dest_id, arg.transfer_admin_id) 

Removes a member from a team. Permission : Team member management Exactly one
of team_member_id, email, or external_id must be provided to identify the
user account. This is not a deactivation where the account can be
re-activated again. Calling members/add with the removed user's email address
will create a new account with a new team_member_id that will not have access
to any content that was shared with the initial account. This endpoint may
initiate an asynchronous job. To obtain the final result of the job, the
client should periodically poll members/remove/job_status/get.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.user**: `Object`, Identity of user to remove/suspend.

**arg.wipe_data**: `Boolean`, If provided, controls if the user's data will
be deleted on their linked devices.

**arg.transfer_dest_id**: `Object | null`, If provided, files from the deleted
member account will be transferred to this user.

**arg.transfer_admin_id**: `Object | null`, If provided, errors during the
transfer process will be sent via email to this user. If the transfer_dest_id
argument was provided, then this argument must be provided as well.

**Returns**: `Object`


### teamMembersRemoveJobStatusGet(arg, arg.async_job_id) 

Once an async_job_id is returned from members/remove , use this to poll the
status of the asynchronous request. Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.async_job_id**: `String`, Id of the asynchronous job. This is the
value of a response returned from the method that launched the job.

**Returns**: `Object`


### teamMembersSendWelcomeEmail(arg, arg.team_member_id, arg.external_id, arg.email) 

Sends welcome email to pending team member. Permission : Team member
management Exactly one of team_member_id, email, or external_id must be
provided to identify the user account. No-op if team member is not pending.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.team_member_id**: `String`, Sends welcome email to pending team member. Permission : Team member
management Exactly one of team_member_id, email, or external_id must be
provided to identify the user account. No-op if team member is not pending.

**arg.external_id**: `String`, Sends welcome email to pending team member. Permission : Team member
management Exactly one of team_member_id, email, or external_id must be
provided to identify the user account. No-op if team member is not pending.

**arg.email**: `String`, Sends welcome email to pending team member. Permission : Team member
management Exactly one of team_member_id, email, or external_id must be
provided to identify the user account. No-op if team member is not pending.

**Returns**: `null`


### teamMembersSetAdminPermissions(arg, arg.user, arg.new_role) 

Updates a team member's permissions. Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.user**: `Object`, Identity of user whose role will be set.

**arg.new_role**: `Object`, The new role of the member.

**Returns**: `Object`


### teamMembersSetProfile(arg, arg.user, arg.new_email, arg.new_external_id, arg.new_given_name, arg.new_surname) 

Updates a team member's profile. Permission : Team member management

**Parameters**

**arg**: `Object`, The request parameters.

**arg.user**: `Object`, Identity of user whose profile will be set.

**arg.new_email**: `String | null`, New email for member.

**arg.new_external_id**: `String | null`, New external ID for member.

**arg.new_given_name**: `String | null`, New given name for member.

**arg.new_surname**: `String | null`, New surname for member.

**Returns**: `Object`


### teamMembersSuspend(arg, arg.user, arg.wipe_data) 

Suspend a member from a team. Permission : Team member management Exactly one
of team_member_id, email, or external_id must be provided to identify the
user account.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.user**: `Object`, Identity of user to remove/suspend.

**arg.wipe_data**: `Boolean`, If provided, controls if the user's data will
be deleted on their linked devices.

**Returns**: `null`


### teamMembersUnsuspend(arg, arg.user) 

Unsuspend a member from a team. Permission : Team member management Exactly
one of team_member_id, email, or external_id must be provided to identify the
user account.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.user**: `Object`, Identity of user to unsuspend.

**Returns**: `null`


### teamReportsGetActivity(arg, arg.start_date, arg.end_date) 

Retrieves reporting data about a team's user activity.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.start_date**: `Object | null`, Optional starting date (inclusive)

**arg.end_date**: `Object | null`, Optional ending date (exclusive)

**Returns**: `Object`


### teamReportsGetDevices(arg, arg.start_date, arg.end_date) 

Retrieves reporting data about a team's linked devices.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.start_date**: `Object | null`, Optional starting date (inclusive)

**arg.end_date**: `Object | null`, Optional ending date (exclusive)

**Returns**: `Object`


### teamReportsGetMembership(arg, arg.start_date, arg.end_date) 

Retrieves reporting data about a team's membership.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.start_date**: `Object | null`, Optional starting date (inclusive)

**arg.end_date**: `Object | null`, Optional ending date (exclusive)

**Returns**: `Object`


### teamReportsGetStorage(arg, arg.start_date, arg.end_date) 

Retrieves reporting data about a team's storage usage.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.start_date**: `Object | null`, Optional starting date (inclusive)

**arg.end_date**: `Object | null`, Optional ending date (exclusive)

**Returns**: `Object`


### usersGetAccount(arg, arg.account_id) 

Get information about a user's account.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.account_id**: `String`, A user's account identifier.

**Returns**: `Object`


### usersGetAccountBatch(arg, arg.account_ids) 

Get information about multiple user accounts.  At most 300 accounts may be
queried per request.

**Parameters**

**arg**: `Object`, The request parameters.

**arg.account_ids**: `Array`, List of user account identifiers.  Should not
contain any duplicate account IDs.

**Returns**: `Object`


### usersGetCurrentAccount(arg) 

Get information about the current user's account.

**Parameters**

**arg**: `null`, The request parameters.

**Returns**: `Object`


### usersGetSpaceUsage(arg) 

Get the space usage information for the current user's account.

**Parameters**

**arg**: `null`, The request parameters.

**Returns**: `Object`



* * *










