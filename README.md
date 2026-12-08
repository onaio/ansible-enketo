Enketo
======

Use this role to setup [Enketo](https://enketo.org) behind [NGINX](https://nginx.org/en).

Role Dependencies
-----------------

 - [onaio.redis](https://github.com/onaio/ansible-redis)
 - [onaio.nvm](http://github.com/onaio/ansible-nvm)

Role Variables
--------------

Check [./defaults/main.yml](./defaults/main.yml) for default values for Ansible variables. Please ensure you provide values as strings (not booleans) for the following boolean variables:
- enketo_validate_page
- enketo_enable_offline
- enketo_managed_by_enketo
- enketo_allow_insecure_transport
- enketo_disable_save_drafts
- enketo_repeat_ordinals
- enketo_validate_continuously

`config.json` holds the API key and encryption keys, so the role writes it with mode `0640`, owned by `enketo_user` and `enketo_group`. The service runs as `enketo_system_user` in group `www-data`; keep it equal to `enketo_user` or keep `enketo_group` as `www-data`, so the service can read the file.

`enketo_less_secure_encryption_key` sets Enketo's `less secure encryption key`, which encrypts the IDs in view-only and single-submission URLs. When it is empty (the default), the role does not render it and Enketo uses its built-in default. On a running instance, setting or changing it changes every existing view-only and single-submission URL, so links that were already sent stop working.

`enketo_google_analytics_measurement_id` sets `google.analytics.measurementId`, which Enketo 7 reads. It defaults to `enketo_google_analytics_ua`.

`enketo_redis_main_password` and `enketo_redis_cache_password` accept `null` (the default) or a plain string. A value that is already a quoted JSON string, such as `'"secret"'`, renders unchanged.

Example Playbook
----------------

Playbook to setup Enketo might look like:

    - name: Setup Enketo
      hosts: enketo-servers
          enketo_api_salt: "some salt"
          enketo_api_token: "some token"
      roles:
        - role: enketo

License
-------

This project is released under the Apache 2 license. Read the [LICENSE.txt](./LICENSE.txt) file for more details.

Authors
-------

Update by [Ona Engineering](https://ona.io)
