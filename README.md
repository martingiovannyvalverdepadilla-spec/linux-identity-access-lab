# LAB-001 — Linux Identity & Access Management

**Project type:** Personal Linux administration lab (not production experience)  
**Environment:** Ubuntu Server 26.04.1 LTS (CLI), VirtualBox  
**Host:** `ubuntuserver-lab`  
**Status:** Access-control tests completed; selected evidence attached; clean-VM reproduction and final assessment pending

## 1. Project Overview

A fictional IT company with 24 employees needed a directory for each department and a shared space for documents. The company also needed to protect departmental files from unauthorized access.

I used four test accounts (`eng01`, `eng02`, `sup01`, and `sup02`) to represent employees from Engineering and Support. I created a parent directory called `departments` and three subdirectories: `engineering`, `support`, and `shared`.

I created the `engineering` and `support` groups and configured Linux permissions and Access Control Lists (ACLs). Only the appropriate department can access its own directory, while both departments can collaborate in `shared`. I also configured default ACLs so new files and subdirectories inherit the intended access rules, subject to their effective permissions.

I tested the design with different user accounts. Authorized users could access their resources, while unauthorized users received `Permission denied`.

## 2. Business Requirements

- Engineering members need to collaborate in their department directory.
- Support members need to collaborate in their department directory.
- Members of one department must not access the other department's restricted directory.
- Both departments need read/write collaboration in `shared`, including creating and deleting shared files.
- New files and subdirectories should receive appropriate inherited ACL entries.
- An unrelated local user must not have ordinary access to the departmental structure.

**Accepted trade-off:** Authorized members of the shared workspace may delete shared files, including files created by other members. Backups and audit controls are outside the access-control implementation in this lab.

## 3. Lab Environment and Design

**Test identities**

| Group | Test users |
|---|---|
| `engineering` | `eng01`, `eng02` |
| `support` | `sup01`, `sup02` |

The administrative account `martin` was used for system administration and an unprivileged access test. Its ability to run `sudo` is separate from normal file access.

**Group membership evidence:** [`id` output for all four test users](evidence/14_group_membership.png) confirms that `eng01` and `eng02` belong to `engineering`, while `sup01` and `sup02` belong to `support`.

**Directory structure**

```text
/srv/departments/
├── engineering/
├── support/
└── shared/
```

**Expected access policy**

| Directory | Engineering | Support | Other ordinary users |
|---|---|---|---|
| `/srv/departments` (traversal) | `r-x` | `r-x` | `---` |
| `engineering/` | `rwx` | `---` | `---` |
| `support/` | `---` | `rwx` | `---` |
| `shared/` | `rwx` | `rwx` | `---` |

These values express the intended policy; actual access depends on the ownership, directory traversal permissions, ACL entries, ACL mask, and the mode of newly created files.

**Configuration evidence:** [parent-directory ACL](evidence/01_parent_directory_acl.png) · [department and shared ACLs](evidence/02_department_shared_acl.png)

## 4. Implementation Overview

1. Created the two department groups and four test users.
2. Added each test user to the appropriate department group.
3. Created the parent directory and three subdirectories under `/srv/departments`.
4. Configured group-based access ACLs and default ACLs for new resources.
5. Restricted the `other` access on the parent directory after noticing that `other::--x` would allow unrelated local users to traverse it.
6. Inspected ACL entries and effective permissions with `getfacl`.

**Design decision:** ACLs were useful because `shared` needed access entries for two separate groups, and default ACLs allowed us to define inherited access rules. A named ACL permission such as `rwx` does not always mean the effective permission is `rwx`; the ACL mask and creation mode can restrict it.

## 5. Testing and Validation

| Test | Expected result | Observed result | Status | Evidence |
|---|---|---|---|---|
| `eng01` enters `engineering/` | Allowed | Access succeeded | PASS | Earlier conversation screenshot; not in selected package |
| `sup01` enters `engineering/` | Denied | `Permission denied` | PASS | [Denied test](evidence/03_support_denied_engineering.png) |
| `sup02` enters `support/` | Allowed | Access succeeded | PASS | Earlier conversation screenshot; not in selected package |
| `eng02` enters `support/` | Denied | `Permission denied` | PASS | Earlier conversation screenshot; not in selected package |
| `eng01` creates a file in `shared/` | Allowed | File created | PASS | [Create and read](evidence/04_engineering_creates_shared_file.png) |
| `sup01` edits a file created by `eng01` in `shared/` | Allowed | Content appended and read successfully | PASS | [Cross-group modification](evidence/05_support_modifies_shared_file.png) |
| `sup02` removes a shared file created by `eng02` | Allowed | Deletion succeeded | PASS | Earlier conversation screenshot; not in selected package |
| A new subdirectory inherits default ACL entries | Inherited access rules | Default entries for both groups observed | PASS | [Inherited directory ACL](evidence/06_default_acl_new_subdirectory.png) |
| A newly created shared text file is writable by both groups | Allowed | Effective `rw-` shown and a cross-group edit succeeded | PASS | [Effective file ACL](evidence/07_effective_acl_new_file.png) |
| `martin` enters `shared/` without `sudo` | Denied | `Permission denied` | PASS | [Unrelated-user denial](evidence/08_unrelated_user_denied.png) |

Some previously reviewed tests are described here without a duplicate screenshot in this curated package. They should not be treated as independently reproducible solely from this repository.

**Interpretation:** The `martin` denial is blocked at the `/srv/departments` parent directory (`other::---`). It does not independently prove which ACL entry on `shared/` would deny access if parent traversal were allowed.

**Evidence package:** 14 selected screenshots are included under [`evidence/`](evidence/), with a full explanation in [`EVIDENCE_INDEX.md`](EVIDENCE_INDEX.md). Review and redact any identifying terminal text before making the repository public.

## 6. Package Inventory

I verified that the `acl` package was installed without changing the system:

```bash
apt list --installed acl
```

**Observed lab result:** `acl` version `2.3.2-2`, architecture `amd64`, status `installed`. [Package screenshot](evidence/09_acl_package_installed.png).

## 7. Recovery and Rollback

An ACL backup is useful because it allows an administrator to restore saved access permissions after an accidental change. It does **not** back up the documents themselves.

I created two separate backups:

- `~/aclbackup.txt` stored the recursive ACL listing for the original `/srv/departments` structure.
- `~/backuptest.txt` stored the permissions for an isolated test directory, `~/backuptest`.

The original ACL backup was created using:

```bash
sudo getfacl -Rp /srv/departments > ~/aclbackup.txt
```

I verified that the file contained ACL entries and restricted its permissions to `600` (`rw-------`) so that only its owner could read and modify it. Evidence: [ACL backup contents](evidence/10_acl_backup_contents.png) · [protected backup permissions](evidence/11_acl_backup_permissions_600.png).

**Controlled recovery test:** I created `~/backuptest`, saved its permission configuration, changed its mode to `407` to simulate an incorrect configuration, and restored the recorded permissions using `setfacl --restore` with `backuptest.txt`. I compared the restored permissions with the backup. Both recorded and restored states were `774` (`rwxrwxr--`). Evidence: [simulated wrong permissions](evidence/12_simulated_permission_error.png) · [restored `getfacl` output](evidence/13_restored_permissions_getfacl.png).

**Important observation:** The first inspection of `backuptest` had shown `775` (`rwxrwxr-x`). I accidentally changed the permissions before saving the test backup and did not record the change at the time. Therefore, the restore test proves recovery to the **saved** state (`774`), not to the very first observed state (`775`). The original `/srv/departments` ACLs were not altered for this recovery test.

## 8. Known Limitations

- Restoration was tested using basic permissions, not a full set of extended and default ACLs.
- The backup files were stored on the same virtual machine, so they would not protect against losing the VM or its storage.
- An accidental, initially undocumented permission change made the test backup different from the first observed configuration.
- The lab used four synthetic test users, not 24 real employee accounts.
- The full build has not yet been independently repeated from a clean VM using only this README.

## 9. Lessons Learned

The most important thing I learned was that I needed to test my configurations instead of assuming they were correct.

For example, I thought my ACLs were correct several times, but testing showed that I needed to change some permissions.

Now I understand that configuring a system is not enough. I also need to verify that it works as expected.

## 10. Reproducibility and Next Review

To reproduce this lab, a reviewer would need to create the groups and test accounts, build the directory tree, apply the recorded ACL policy, and repeat the positive and negative access tests above. **The precise command-by-command build record and clean-VM reproduction test are still pending**, so this README is not yet a complete installation runbook.

**Next closure tasks:** redact/review the attached evidence, record exact configuration steps/ACL exports needed for rebuilding, and complete the final technical assessment.

## References

- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)
- [getfacl(1) manual](https://man7.org/linux/man-pages/man1/getfacl.1.html)
- [setfacl(1) manual](https://man7.org/linux/man-pages/man1/setfacl.1.html)
