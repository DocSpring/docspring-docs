---
title: Uninstall Convox and DocSpring
description: Remove DocSpring Enterprise and every AWS resource that Convox created from your AWS account.
sidebar:
  label: Uninstall
  order: 7
---

Uninstalling deletes your DocSpring database and files. Export anything you want to keep first.

The uninstall only deletes the resources that Convox and the install script created, so it's safe in an AWS account
that has other resources. Run these steps in order, from the `convox` folder of your `docspring-enterprise` checkout,
signed in to AWS as you were for the install:

1. Turn off the database's deletion protection. Its identifier is `<rack name>-rds-<random_id>`, with `random_id` from
   `.installer_config.json`, and the RDS console lists it too:

   ```bash
   aws rds modify-db-instance --db-instance-identifier <identifier> \
     --no-deletion-protection --apply-immediately
   ```

2. Empty the S3 bucket that holds your templates and PDFs, including its old versions: in the S3 console, select the
   bucket and click **Empty**. Its name is in `DOCSPRING_AWS_UPLOADS_S3_BUCKET` (`convox env | grep S3_BUCKET`).

3. Delete the `docspring` app:

   ```bash
   convox apps delete docspring
   ```

4. Uninstall the rack. This deletes every AWS resource that its Terraform config manages, including the database,
   Redis and the bucket:

   ```bash
   convox rack uninstall "$(cat .rack_name)"
   ```

5. Delete what the uninstall keeps:
   - The database's final snapshot, `<identifier>-final-snapshot`, which is kept so that you can restore your data.
     Delete it once you no longer need it: AWS charges for its storage.
   - The rack's CloudWatch log groups, `/convox/<rack name>/docspring` and `/convox/<rack name>/system`.

   ```bash
   aws rds delete-db-snapshot --db-snapshot-identifier <identifier>-final-snapshot
   aws logs delete-log-group --log-group-name "/convox/$(cat .rack_name)/docspring"
   aws logs delete-log-group --log-group-name "/convox/$(cat .rack_name)/system"
   ```
