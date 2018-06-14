Note all the steps to setup one dev environment on new Linux platform.

1. Uninstall yum of the new Linux os:
`rpm -qa|grep yum|xargs rpm -e --nodeps`
And check if the yum has been uninstall clean:
`rpm -qa|grep yum`

2. Download required yum and all its related rpm packages:
`wget `
