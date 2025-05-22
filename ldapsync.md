Well, with the latest major community release [25.1](https://forum.opnsense.org/index.php?topic=45460.0), the great opnsense team implemented again numerous new improvements.

Unfortunately, the conversion of the user management to MVC/API was accompanied by the removal the old manual LDAP importer.
Our workflow relied on this feature, as we imported users from ldap, injected TOTP seeds from ldap using our own script, and were thus able to offer users to use openvpn with the same credentials and TOTP like for other services.

So, we were missing the *the old manual LDAP importer*, and it seems [we where not the only one](https://forum.opnsense.org/index.php?topic=45606)

So we made up our minds, and decided to add the missing feature to our [opnsense ansible role](https://github.com/Rosa-Luxemburgstiftung-Berlin/ansible-opnsense)

With the new feature, the manual tasks of importing and removing vanished users is completely automated.
On each ansible run new users are imported, existing users updated if required and vanished users removed from the opnsense boxes.

For the interested, her a short howto:



***


  1. [install ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html) (we are trying to support the latest versions, currently ansible 11.4.0 / ansible-core 2.18.4)
  2. create your [ansible inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html) with the opnsense devices
  3. install requirements for the role:
     ```yaml
     sudo apt install python3-lxml php-cli php-xml ldb-tools samba-dsdb-modules python3-passlib
     ```
  4. install the roles [ansible-opnsense](https://github.com/Rosa-Luxemburgstiftung-Berlin/ansible-opnsense) and [ansible-opnsense-facts](https://github.com/Rosa-Luxemburgstiftung-Berlin/ansible-opnsense-facts)
  5. create your playbook
     ```yaml
     - hosts: firewalls
       gather_facts: true
       become: false
       roles:
         - ansible-opnsense-facts  # optional - required for some tasks
         - ansible-opnsense
     ```
  6. configure ldapsync
     ```yaml
     # group_vars/firewalls.yaml

     # enable ldap sync
     opn_sync_users_from_ldap: true

     opn_sync_users_from_ldap_remove_vanished: false

     # ldap settings
     opn_sync_users_ldap_url: ldaps://dc.example.org
     opn_sync_users_ldap_scope: sub  # one|sub|base
     opn_sync_users_ldap_basedn: OU=Users,DC=example,DC=org

     # ldap auth params
     opn_sync_users_ldap_auth:
      - --user=ldapaccount
      - --workgroup=WGP
      - --password={{ ldappw }}
     # and define the ldappw vaulted
     ldappw: !vault | ...

     # ldap fields to fetch and map to opn user
     # map of opnsense user field -> ldap field
     opn_sync_users_ldap_fields:
       name: sAMAccountName
       descr: cn
       email: mail
       uuid: objectGUID
     ```
     more details can be found in the README file of the role [ansible-opnsense](https://github.com/Rosa-Luxemburgstiftung-Berlin/ansible-opnsense) and the [defaults var file](https://github.com/Rosa-Luxemburgstiftung-Berlin/ansible-opnsense/blob/main/defaults/main.yml)
  7. run `ansible-playbook -t facts,fetch,user,unset,copy ... -D YourPlayBook.yml`
     the tasks `facts,fetch,user,unset,copy` are the minimal set of tasks required.
  8. enjoy

Hope this might be of some help ...

If you encounter problems, use `ansible-playbook -v -e nolog_ldapusersync=false ...` to get debug output.