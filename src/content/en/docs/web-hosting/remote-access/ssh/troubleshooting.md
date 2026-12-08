---
title: Troubleshooting
eleventyNavigation:
  key: SSH troubleshooting
  parent: SSH
  order: 9
---

## Connection

If you have connection problems, then use the `ssh -v [account]@ssh-[account].alwaysdata.net` command to get more
information.

After a number of failed login attempts on the server, an
[IP block](/en/docs/technical-specifications/network/#intrusion-prevention) occurs.

> [!NOTE]
> alwaysdata keeps connection logs. In exceptional cases, you can request a copy.

### Too many authentication failures

This is an SSH key problem. Specify the matching key. If you can't find it, then log in with your password and update
the `$HOME/.ssh/authorized_keys` file.

### WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!

An account can move to another SSH server. **Remote access > SSH** shows the new fingerprints.

Update the `known_hosts` file with the following command:

```ssh
ssh-keygen -R ssh-[account].alwaysdata.net
```

### Input/output error

This error comes from operations on our side. Wait until they're complete. For more information, you can also contact
[support](https://admin.alwaysdata.com/support/add/).

## Permissions

Multiple SSH users can cause unwanted side effects—for example, errors when you access some files or delete folders.

In this case, you can do one of the following:

- Delete the SSH user that causes the problem. Its files are then reassigned automatically to the main user.
- Use the `chmod` command, as the user that owns the files, to give the necessary permissions to the group.

> [!CAUTION] Warning
> The processes that a site (**Web > Sites**) starts, typically *Apache* or *PHP*, run as the main user.
