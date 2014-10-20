When developing for MyUSA, you may find it helpful to be an administrator.  To enable a user as administrator, follow these steps:

1. Open a rails console

  `bundle exec rails console`

1. Find your user account

  `User.all`

1. Make the user an admin

  `User.find(1).has_role!(:admin)`

Questions:

1. How do you un-make someone an admin?

1. What does this change to in the next rev of roles?