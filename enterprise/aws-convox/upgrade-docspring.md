---
title: Upgrade DocSpring
description: Upgrade DocSpring Enterprise on Convox to a new release with a rolling, zero-downtime deploy.
sidebar:
  order: 3
---

1. Read the [release notes](https://docspring.com/enterprise-releases) of the new version, and of any versions between
   yours and it.
2. Back up the database: [Upgrades](/docs/enterprise/upgrades/) says how, and what to do if an upgrade fails.
3. In the `convox` folder of your `docspring-enterprise` checkout, change the version tag on every `image:` line in
   `convox.yml`.
4. Run the update script:

   ```bash
   ./update.sh
   ```

The script builds a release from `convox.yml`, runs the release command (`run_as_deploy rake db:prepare`, which runs
any new database migrations) with that release, and only if that succeeds promotes it. Convox replaces the containers
a few at a time, so DocSpring stays up during the upgrade.

`./update.sh` also deploys any other change to `convox.yml` or to the app's environment variables.

## Go back to the previous release

`convox releases` lists your releases. To go back to an earlier one:

```bash
convox releases rollback <release ID> --rack "$(cat .rack_name)" --wait
```

The database stays as it is: our migrations keep the previous release working. Before going back further than one
release, contact [support@docspring.com](mailto:support@docspring.com), since restoring the backup is the only way to
undo a migration.
