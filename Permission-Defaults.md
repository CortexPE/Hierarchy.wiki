# Introduction
By default, and because of PocketMine's inheritance of the Bukkit API architecture, plugins can declare permission defaults and PocketMine itself does so as well.


These permissions (when default, or when the player is on Operator status [OP]) will always be allowed for the users regardless if they are added, Hence the name "default permissions".


# The issue with flexibility and customizability
This used to be a pain to deal with on the Server Owners' perspective, as they want to control every aspect of what is accessible to the players in a very easy way.


This issue has been solved with Hierarchy's `ignorePermissionDefaults` option.

## The `ignorePermissionDefaults` toggle:
What the option does, is it disables all the default permissions unless they are added to the players themselves, Regardless if they are default permissions or not.

<details><summary><strong>The Effects</strong></summary>
<p>

> If the toggle is disabled (it is disabled by default), PocketMine will consider permission defaults regardless if it's added to the players. e.g. The default PocketMine commands
>
>
> If the toggle is enabled, all permissions are STRICTLY based on how the configurations on Hierarchy is set-up. Not based on what other plugins has put it as a default permission or not.

</p>
</details>

<details><summary><strong>Will this disable all the PocketMine default permissions on an untouched Hierarchy + PM setup?</strong></summary>
<p>

> No, it wouldn't as the toggle is disabled by default... And, the default permissions are also loaded into Hierarchy's data source upon creation.

</p>
</details>