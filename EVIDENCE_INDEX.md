# LAB-001 — Selected screenshot evidence

The screenshots were selected from those uploaded in the conversation. They document the reported lab behavior, but do not independently establish a complete clean-VM reproduction.

| Screenshot | Why we selected it | README section |
|---|---|---|
| `evidence/01_parent_directory_acl.png` | Access ACL on /srv/departments; engineering/support r-x, other --- | Architecture & Design |
| `evidence/02_department_shared_acl.png` | Access and default ACLs on engineering, support and shared directories | Architecture & Design |
| `evidence/03_support_denied_engineering.png` | Negative test: sup01 cannot enter engineering | Testing & Validation |
| `evidence/04_engineering_creates_shared_file.png` | Positive test: eng01 creates and reads a shared file | Testing & Validation |
| `evidence/05_support_modifies_shared_file.png` | Cross-group collaboration: sup01 appends content to file created by eng01 | Testing & Validation |
| `evidence/06_default_acl_new_subdirectory.png` | Inherited default ACLs on architecture subdirectory | Testing & Validation |
| `evidence/07_effective_acl_new_file.png` | New text file ACL shows both groups effective rw- | Testing & Validation |
| `evidence/08_unrelated_user_denied.png` | martin cannot traverse departmental directories without sudo; blocked at parent | Testing & Validation |
| `evidence/09_acl_package_installed.png` | APT verification: acl installed, 2.3.2-2 amd64 | Package Inventory |
| `evidence/10_acl_backup_contents.png` | Stored ACL export includes recorded paths and ACL entries | Recovery & Rollback |
| `evidence/11_acl_backup_permissions_600.png` | Backup file protected with mode 600 | Recovery & Rollback |
| `evidence/12_simulated_permission_error.png` | Controlled chmod 407 on backuptest | Recovery & Rollback |
| `evidence/13_restored_permissions_getfacl.png` | After restore, permissions equal saved mode 774; not original first-observed 775 | Recovery & Rollback |
| `evidence/14_group_membership.png` | The four test accounts belong to their intended department groups (`id`) | Lab Environment and Design |

## Review before public GitHub upload

- Verify terminal screenshots contain no passwords, secrets, machine IDs, personal details, or sensitive usernames. Some images still visibly show the local account name and hostname.
- Avoid uploading unrelated personal directory listings or the actual backup export unless needed; evidence captures here show only selected outputs.
- The test restored permissions to **774** as saved in the backup; it does not prove restoration to the initial observed **775**.
- ACL export backs up ACL configuration, **not** the files or their content.
- A future clean-VM reproduction and full extended/default ACL restore remain unverified.
