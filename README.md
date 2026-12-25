# stigvalidated-debian13_cis

StigValidated: an independent CINC Auditor (InSpec-compatible) check of a host hardened with the StigForge role
`debian13_cis` release `v0.3.58`.

Generated from StigForge role debian13_cis v0.3.58 (stigforge ac036b8e6b054164789f8324024b86941d1cae39).

**This repo is generated. Do not edit it by hand.** Report problems as
[issues](https://github.com/stigready/stigvalidated-debian13_cis/issues); fixes are made in StigReady's generator and published here as a
regenerated commit.

Each folder below is one CINC profile for one benchmark level. Each has one control for every SSG rule the role
applies at that level, and each control evaluates that rule's OVAL check from SSG 0.1.83 (`ssg-debian13-ds.xml`). The controls are
generated from the scanner's check, never from the role's Ansible, so the role cannot grade itself. Generated against StigForge commit `ac036b8e6b054164789f8324024b86941d1cae39`, by StigReady's generator at `7f12ad049f0f` (generator 0.3.1).

**The folder name is the role's `stigforge_profile` value.** Use the folder that matches the level you applied the
role with. If you didn't set `stigforge_profile`, the role applied `cis-l1`.

| Folder = `stigforge_profile` | SSG profile | rules the role applies | controls | tested | stand-ins | SSG profile selects | selected, not applied by the role |
|---|---|---|---|---|---|---|---|
| [`cis-l1/`](cis-l1/) (role default) | `cis_level1_server` | 357 | 357 | 357 | 0 | 426 | 69 |
| [`cis-l2/`](cis-l2/) | `cis_level2_server` | 443 | 443 | 443 | 0 | 544 | 101 |
| [`cis-ws-l1/`](cis-ws-l1/) | `cis_level1_workstation` | 334 | 334 | 334 | 0 | 399 | 65 |
| [`cis-ws-l2/`](cis-ws-l2/) | `cis_level2_workstation` | 422 | 422 | 422 | 0 | 523 | 101 |


### What this profile does not test, and why

"Selected, not applied by the role" is every rule the SSG profile scores that the role does not remediate, so this
profile has no control for it. Each one is classified from a source, never guessed: `exempt:cloud-ami` and
`hold:cloud-ami` come from StigForge's `policy/cloud-ami.yml` (documented cloud exemptions and deliberate deferrals);
`overlay:<profile>` means a hand-authored, cited control in StigReady's image checks covers it; **`owed`** means nothing
known covers it: a StigForge coverage gap or a control still to be written. `owed` is the default, so that nothing is
quietly presumed covered.

<details>
<summary><code>cis-l1/</code>: 69 rules OpenSCAP scores that this profile does not test (`exempt:cloud-ami` 3, `owed` 66)</summary>

| Why | Rules | Which |
|---|---:|---|
| `exempt:cloud-ami` | 3 | `dconf_gnome_screensaver_idle_delay`, `grub2_password`, `grub2_uefi_password` |
| `owed` | 66 | `account_unique_id`, `account_unique_name`, `accounts_password_all_shadowed`, `accounts_password_last_change_is_in_past`, `accounts_password_pam_pwquality_enabled`, `accounts_password_pam_unix_enabled`, `accounts_password_pam_unix_no_remember`, `accounts_password_set_max_life_existing`, `accounts_password_warn_age_login_defs`, `accounts_root_gid_zero`, `accounts_root_path_dirs_no_write`, `accounts_umask_root`, `check_ufw_active`, `chronyd_run_as_chrony_user`, `dconf_gnome_banner_enabled`, `dconf_gnome_disable_automount`, `dconf_gnome_disable_automount_open`, `dconf_gnome_disable_autorun`, `dconf_gnome_disable_user_list`, `dconf_gnome_login_banner_text`, `dconf_gnome_screensaver_lock_delay`, `dconf_gnome_screensaver_lock_enabled`, `ensure_root_access_controlled`, `file_groupownerships_var_log`, `file_ownerships_var_log`, `file_permissions_unauthorized_world_writable`, `gid_passwd_group_same`, `gnome_gdm_disable_xdmcp`, `group_unique_id`, `group_unique_name`, `groups_no_zero_gid_except_root`, `grub2_enable_apparmor`, `has_nonlocal_mta`, `kernel_module_atm_disabled`, `kernel_module_can_disabled`, `kernel_module_cramfs_disabled`, `kernel_module_dccp_disabled`, `kernel_module_firewire-core_disabled`, `kernel_module_freevxfs_disabled`, `kernel_module_hfs_disabled`, `kernel_module_hfsplus_disabled`, `kernel_module_jffs2_disabled`, `kernel_module_rds_disabled`, `kernel_module_sctp_disabled`, `kernel_module_tipc_disabled`, `kernel_module_usb-storage_disabled`, `no_dirs_unowned_by_root`, `no_empty_passwords_unix`, `no_files_unowned_by_user`, `no_forward_files`, `no_invalid_shell_accounts_unlocked`, `no_netrc_files`, `no_rsh_trust_files`, `ntp_single_service_active`, `partition_for_dev_shm`, `partition_for_tmp`, `postfix_network_listening_disabled`, `root_path_all_dirs`, `root_path_no_dot`, `sshd_limit_user_access`, `sshd_use_strong_ciphers`, `sysctl_reapply_after_network`, `systemd_journal_upload_server_tls`, `systemd_journal_upload_url`, `ufw_default_incoming_rule`, `ufw_disabled_routed` |

</details>

<details>
<summary><code>cis-l2/</code>: 101 rules OpenSCAP scores that this profile does not test (`exempt:cloud-ami` 4, `owed` 97)</summary>

| Why | Rules | Which |
|---|---:|---|
| `exempt:cloud-ami` | 4 | `dconf_gnome_screensaver_idle_delay`, `grub2_password`, `grub2_uefi_password`, `sudo_require_authentication` |
| `owed` | 97 | `account_unique_id`, `account_unique_name`, `accounts_password_all_shadowed`, `accounts_password_last_change_is_in_past`, `accounts_password_pam_pwquality_enabled`, `accounts_password_pam_unix_enabled`, `accounts_password_pam_unix_no_remember`, `accounts_password_set_max_life_existing`, `accounts_password_warn_age_login_defs`, `accounts_passwords_pam_faillock_root_unlock_time`, `accounts_root_gid_zero`, `accounts_root_path_dirs_no_write`, `accounts_umask_root`, `aide_check_audit_tools`, `apt_disable_weak_dependencies`, `audit_rules_execution_chacl`, `audit_rules_execution_chcon`, `audit_rules_execution_setfacl`, `audit_rules_privileged_commands_kmod`, `audit_rules_privileged_commands_usermod`, `audit_rules_suid_auid_privilege_function`, `auditd_data_disk_error_action`, `auditd_data_disk_full_action`, `auditd_data_retention_action_mail_acct`, `auditd_data_retention_admin_space_left_action`, `auditd_data_retention_max_log_file`, `auditd_data_retention_max_log_file_action`, `auditd_data_retention_space_left_action`, `check_ufw_active`, `chronyd_run_as_chrony_user`, `dconf_gnome_banner_enabled`, `dconf_gnome_disable_automount`, `dconf_gnome_disable_automount_open`, `dconf_gnome_disable_autorun`, `dconf_gnome_disable_user_list`, `dconf_gnome_login_banner_text`, `dconf_gnome_screensaver_lock_delay`, `dconf_gnome_screensaver_lock_enabled`, `ensure_root_access_controlled`, `file_group_ownership_var_log_audit`, `file_groupownerships_var_log`, `file_ownership_var_log_audit_stig`, `file_ownerships_var_log`, `file_permissions_unauthorized_world_writable`, `gid_passwd_group_same`, `gnome_gdm_disable_xdmcp`, `group_unique_id`, `group_unique_name`, `groups_no_zero_gid_except_root`, `grub2_enable_apparmor`, `has_nonlocal_mta`, `kernel_module_atm_disabled`, `kernel_module_can_disabled`, `kernel_module_cramfs_disabled`, `kernel_module_dccp_disabled`, `kernel_module_firewire-core_disabled`, `kernel_module_freevxfs_disabled`, `kernel_module_hfs_disabled`, `kernel_module_hfsplus_disabled`, `kernel_module_jffs2_disabled`, `kernel_module_overlayfs_disabled`, `kernel_module_rds_disabled`, `kernel_module_sctp_disabled`, `kernel_module_squashfs_disabled`, `kernel_module_tipc_disabled`, `kernel_module_udf_disabled`, `kernel_module_usb-storage_disabled`, `no_dirs_unowned_by_root`, `no_empty_passwords_unix`, `no_files_unowned_by_user`, `no_forward_files`, `no_invalid_shell_accounts_unlocked`, `no_netrc_files`, `no_nologin_in_shells`, `no_rsh_trust_files`, `ntp_single_service_active`, `partition_for_dev_shm`, `partition_for_home`, `partition_for_tmp`, `partition_for_var`, `partition_for_var_log`, `partition_for_var_log_audit`, `partition_for_var_tmp`, `postfix_network_listening_disabled`, `root_path_all_dirs`, `root_path_no_dot`, `rsyslog_remote_tls`, `sshd_limit_user_access`, `sshd_use_strong_ciphers`, `sysctl_reapply_after_network`, `systemd_journal_upload_server_tls`, `systemd_journal_upload_url`, `ufw_default_incoming_rule`, `ufw_default_outgoing_rule`, `ufw_disabled_routed`, `zipl_audit_argument`, `zipl_audit_backlog_limit_argument` |

</details>

<details>
<summary><code>cis-ws-l1/</code>: 65 rules OpenSCAP scores that this profile does not test (`exempt:cloud-ami` 3, `owed` 62)</summary>

| Why | Rules | Which |
|---|---:|---|
| `exempt:cloud-ami` | 3 | `dconf_gnome_screensaver_idle_delay`, `grub2_password`, `grub2_uefi_password` |
| `owed` | 62 | `account_unique_id`, `account_unique_name`, `accounts_password_all_shadowed`, `accounts_password_last_change_is_in_past`, `accounts_password_pam_pwquality_enabled`, `accounts_password_pam_unix_enabled`, `accounts_password_pam_unix_no_remember`, `accounts_password_set_max_life_existing`, `accounts_password_warn_age_login_defs`, `accounts_root_gid_zero`, `accounts_root_path_dirs_no_write`, `accounts_umask_root`, `check_ufw_active`, `chronyd_run_as_chrony_user`, `dconf_gnome_banner_enabled`, `dconf_gnome_disable_autorun`, `dconf_gnome_disable_user_list`, `dconf_gnome_login_banner_text`, `dconf_gnome_screensaver_lock_delay`, `dconf_gnome_screensaver_lock_enabled`, `ensure_root_access_controlled`, `file_groupownerships_var_log`, `file_ownerships_var_log`, `file_permissions_unauthorized_world_writable`, `gid_passwd_group_same`, `gnome_gdm_disable_xdmcp`, `group_unique_id`, `group_unique_name`, `groups_no_zero_gid_except_root`, `grub2_enable_apparmor`, `has_nonlocal_mta`, `kernel_module_atm_disabled`, `kernel_module_can_disabled`, `kernel_module_cramfs_disabled`, `kernel_module_dccp_disabled`, `kernel_module_freevxfs_disabled`, `kernel_module_hfs_disabled`, `kernel_module_hfsplus_disabled`, `kernel_module_jffs2_disabled`, `kernel_module_rds_disabled`, `kernel_module_sctp_disabled`, `kernel_module_tipc_disabled`, `no_dirs_unowned_by_root`, `no_empty_passwords_unix`, `no_files_unowned_by_user`, `no_forward_files`, `no_invalid_shell_accounts_unlocked`, `no_netrc_files`, `no_rsh_trust_files`, `ntp_single_service_active`, `partition_for_dev_shm`, `partition_for_tmp`, `postfix_network_listening_disabled`, `root_path_all_dirs`, `root_path_no_dot`, `sshd_limit_user_access`, `sshd_use_strong_ciphers`, `sysctl_reapply_after_network`, `systemd_journal_upload_server_tls`, `systemd_journal_upload_url`, `ufw_default_incoming_rule`, `ufw_disabled_routed` |

</details>

<details>
<summary><code>cis-ws-l2/</code>: 101 rules OpenSCAP scores that this profile does not test (`exempt:cloud-ami` 4, `owed` 97)</summary>

| Why | Rules | Which |
|---|---:|---|
| `exempt:cloud-ami` | 4 | `dconf_gnome_screensaver_idle_delay`, `grub2_password`, `grub2_uefi_password`, `sudo_require_authentication` |
| `owed` | 97 | `account_unique_id`, `account_unique_name`, `accounts_password_all_shadowed`, `accounts_password_last_change_is_in_past`, `accounts_password_pam_pwquality_enabled`, `accounts_password_pam_unix_enabled`, `accounts_password_pam_unix_no_remember`, `accounts_password_set_max_life_existing`, `accounts_password_warn_age_login_defs`, `accounts_passwords_pam_faillock_root_unlock_time`, `accounts_root_gid_zero`, `accounts_root_path_dirs_no_write`, `accounts_umask_root`, `aide_check_audit_tools`, `apt_disable_weak_dependencies`, `audit_rules_execution_chacl`, `audit_rules_execution_chcon`, `audit_rules_execution_setfacl`, `audit_rules_privileged_commands_kmod`, `audit_rules_privileged_commands_usermod`, `audit_rules_suid_auid_privilege_function`, `auditd_data_disk_error_action`, `auditd_data_disk_full_action`, `auditd_data_retention_action_mail_acct`, `auditd_data_retention_admin_space_left_action`, `auditd_data_retention_max_log_file`, `auditd_data_retention_max_log_file_action`, `auditd_data_retention_space_left_action`, `check_ufw_active`, `chronyd_run_as_chrony_user`, `dconf_gnome_banner_enabled`, `dconf_gnome_disable_automount`, `dconf_gnome_disable_automount_open`, `dconf_gnome_disable_autorun`, `dconf_gnome_disable_user_list`, `dconf_gnome_login_banner_text`, `dconf_gnome_screensaver_lock_delay`, `dconf_gnome_screensaver_lock_enabled`, `ensure_root_access_controlled`, `file_group_ownership_var_log_audit`, `file_groupownerships_var_log`, `file_ownership_var_log_audit_stig`, `file_ownerships_var_log`, `file_permissions_unauthorized_world_writable`, `gid_passwd_group_same`, `gnome_gdm_disable_xdmcp`, `group_unique_id`, `group_unique_name`, `groups_no_zero_gid_except_root`, `grub2_enable_apparmor`, `has_nonlocal_mta`, `kernel_module_atm_disabled`, `kernel_module_can_disabled`, `kernel_module_cramfs_disabled`, `kernel_module_dccp_disabled`, `kernel_module_firewire-core_disabled`, `kernel_module_freevxfs_disabled`, `kernel_module_hfs_disabled`, `kernel_module_hfsplus_disabled`, `kernel_module_jffs2_disabled`, `kernel_module_overlayfs_disabled`, `kernel_module_rds_disabled`, `kernel_module_sctp_disabled`, `kernel_module_squashfs_disabled`, `kernel_module_tipc_disabled`, `kernel_module_udf_disabled`, `kernel_module_usb-storage_disabled`, `no_dirs_unowned_by_root`, `no_empty_passwords_unix`, `no_files_unowned_by_user`, `no_forward_files`, `no_invalid_shell_accounts_unlocked`, `no_netrc_files`, `no_nologin_in_shells`, `no_rsh_trust_files`, `ntp_single_service_active`, `partition_for_dev_shm`, `partition_for_home`, `partition_for_tmp`, `partition_for_var`, `partition_for_var_log`, `partition_for_var_log_audit`, `partition_for_var_tmp`, `postfix_network_listening_disabled`, `root_path_all_dirs`, `root_path_no_dot`, `rsyslog_remote_tls`, `sshd_limit_user_access`, `sshd_use_strong_ciphers`, `sysctl_reapply_after_network`, `systemd_journal_upload_server_tls`, `systemd_journal_upload_url`, `ufw_default_incoming_rule`, `ufw_default_outgoing_rule`, `ufw_disabled_routed`, `zipl_audit_argument`, `zipl_audit_backlog_limit_argument` |

</details>

### Ids SSG does not carry

SSG 0.1.83 has no id of these kinds for the levels below, so their controls have no such tag. This is a gap in the
datastream, not something the role or this profile left out. CCIs are in no SSG datastream and are not tagged on any
level.

| Level | Missing id | Why |
|---|---|---|
| `cis-l1/` | `cis` (CIS section) | ssg-debian13-ds.xml has 4 CIS benchmark references, none on a rule the role applies |
| `cis-l2/` | `cis` (CIS section) | ssg-debian13-ds.xml has 4 CIS benchmark references, none on a rule the role applies |
| `cis-ws-l1/` | `cis` (CIS section) | ssg-debian13-ds.xml has 4 CIS benchmark references, none on a rule the role applies |
| `cis-ws-l2/` | `cis` (CIS section) | ssg-debian13-ds.xml has 4 CIS benchmark references, none on a rule the role applies |

## How to use

### 1. Requirements

| On your workstation | On the target |
|---|---|
| [CINC Auditor](https://cinc.sh/start/auditor/) 7.x (`cinc-auditor version`), or Chef InSpec | SSH, as a user with `sudo` |
| `git`; Python 3.9+ only for the agreement check in step 7 | Nothing to install. The probes run shell commands over SSH |

A hardened host normally sets `PermitRootLogin no`, so connect as its sudo user (`ec2-user`, `ubuntu`, `rocky`, ...).
Several probes read root-only files such as `/etc/shadow`, so **`--sudo` is required**. Without it, those controls fail.
The StigReady images' cloud-init user has passwordless sudo, so leave `--sudo-password` out. Pass it only if your
user's sudo asks for a password, and read the password at a prompt, never on the command line.

**STIG levels run in FIPS mode.** A FIPS-mode sshd rejects ed25519 keys, and cinc-auditor's bundled net-ssh cannot sign
with ECDSA under its OpenSSL 3. Use an **RSA 3072+** key; it is the one type both ends accept.

**Many keys in your ssh-agent?** A hardened sshd allows few authentication attempts (`MaxAuthTries`), and an agent that
offers every key it holds gets the connection cut with "Too many authentication failures". Offer only the key you pass
with `-i`: set `IdentitiesOnly yes` for the host in `~/.ssh/config`, or run with `SSH_AUTH_SOCK=` unset.

A full STIG level takes about two minutes against an x86_64 host on the same network; probes walk the filesystem, so
large or slow disks (or an emulated guest) take longer.

### 2. Get the repo, pinned

Pin a commit, never a moving branch. Pin the latest commit: it carries this repo's `LICENSE` (Apache-2.0 AND
BSD-3-Clause).

```bash
git clone https://github.com/stigready/stigvalidated-debian13_cis.git
git -C stigvalidated-debian13_cis rev-parse HEAD     # the latest commit: pin this one as <commit> below
```

Commits before the commit that added this `LICENSE` are under the earlier StigReady licence, not Apache-2.0: their
own `LICENSE` file says what it grants.

### 3. Run one level against a host

```bash
cinc-auditor exec stigvalidated-debian13_cis/cis-l2 --chef-license accept-silent \
  -t ssh://ec2-user@<host> -i ~/.ssh/<key>.pem --sudo \
  --reporter cli json:debian13_cis-cis-l2.json
```

Only if sudo needs a password:

```bash
read -rs SUDO_PW   # typed at the prompt: never in shell history or a file
cinc-auditor exec stigvalidated-debian13_cis/cis-l2 --chef-license accept-silent \
  -t ssh://<user>@<host> -i ~/.ssh/<key> --sudo --sudo-password "$SUDO_PW" \
  --reporter cli json:debian13_cis-cis-l2.json
```

Use the folder for the level the role was applied with. Running a different level measures the wrong thing.

### 4. Run it against an AMI

Launch an instance from the AMI, wait for SSH, then run step 3 against the instance's address. Any security group that
allows SSH from where you run CINC works. The profile only reads; it never changes the host. Terminate the instance when
you are done.

### 5. Use it from your own profile or pipeline

CINC can depend on a single folder of this repo:

```yaml
# inspec.yml of your profile
depends:
  - name: debian13_cis-cis-l2
    git: https://github.com/stigready/stigvalidated-debian13_cis.git
    commit: <commit>
    relative_path: cis-l2
```

```ruby
# controls/debian13_cis.rb
include_controls 'debian13_cis-cis-l2'
```

Then `cinc-auditor vendor .` and `cinc-auditor exec . -t ssh://... --sudo`.

### 6. Read the result

| You see | Means |
|---|---|
| ✔ pass | The rule's OVAL check is true on the host |
| ✖ fail | The check is false. Either the rule is not met, or the evaluator could not decide (the message says which). An evaluator error never counts as a pass |
| ↺ skip, *not applicable* | The rule's platform check is false on this host. Same as OpenSCAP's `notapplicable` |
| ↺ skip, *STAND-IN* | The rule has no OVAL check in the datastream, so it is untested and counted in `parity.json` |

Exit codes:

| Code | Means |
|---|---|
| `0` | Every control passed |
| `100` | At least one failure |
| `101` | No failures, at least one skip |
| `1` | The run itself failed |

Most hosts skip some rules, but exit `101` alone does not mean the host was checked: a run in which every control
skipped (a wrong target, a stand-in-only profile) also exits `101`. In CI read the JSON report instead of the exit
code. This passes only if nothing failed and at least one control passed:

```bash
cinc-auditor exec stigvalidated-debian13_cis/"$STIGFORGE_PROFILE" --chef-license accept-silent \
  -t ssh://"$USER"@"$HOST" -i "$KEY" --sudo \
  --reporter cli json:cinc.json
python3 - cinc.json <<'EOF'
import json, sys
r = [s["status"] for p in json.load(open(sys.argv[1]))["profiles"]
     for c in p["controls"] for s in c["results"]]
print(r.count("passed"), "passed,", r.count("failed"), "failed,", r.count("skipped"), "skipped")
sys.exit(0 if r.count("failed") == 0 and r.count("passed") > 0 else 1)
EOF
```

Compare the `passed` count with `tested` in the table above: far fewer passes than that means most controls were
skipped.

### 7. Check it against OpenSCAP

A CINC pass is half the evidence. To check that the two scanners agree rule by rule, scan the same host with OpenSCAP
against the same datastream (`ssg-debian13-ds.xml`, SSG 0.1.83) and the same SSG profile (the table above), then compare with the
script in this repo (Python 3 standard library only):

```bash
python3 stigvalidated-debian13_cis/tools/oval-agreement.py --oscap results.xml --cinc debian13_cis-cis-l2.json --json agreement.json
```

It exits 0 only if every rule both evaluated agrees and the comparison covers enough of the profile. If they disagree,
please open an issue with both result files: a disagreement is treated as a defect in this profile first.

## What is in each folder

| Path | Holds |
|---|---|
| `inspec.yml` | The profile for that level |
| `controls/<level>-<family>.rb` | One control per rule the role applies at that level, one file per SSG rule-id family (`accounts`, `audit`, `file`, `package`, `sshd`, `sysctl`, ...; small families pooled in `misc`) so a change to one rule is a reviewable diff |
| `files/oval-bundle.json` | The OVAL definitions, with variables resolved against that level's SSG profile |
| `libraries/` | The OVAL evaluator |
| `parity.json` | The rule-by-rule counts in the table above, the StigForge commit generated against, the generator commit and version, every rule id, and the per-rule classification of what is not tested |

At the top level, `tools/` holds the agreement script and the commit check this repo's CI runs.

## Versions

These profiles were generated against the StigForge `debian13_cis` role release `v0.3.58`. No image build evidence is published here yet.
`inspec.yml`'s `version` is the generator's version, not the role's.

## Support

Best effort, through [GitHub issues](https://github.com/stigready/stigvalidated-debian13_cis/issues) on this repo. StigReady Applied
customers also have support@stigready.com.

## Licence

`Apache-2.0 AND BSD-3-Clause`. The SSG-derived content (rule ids, titles, rationale, references and OVAL definitions) is BSD-3-Clause, with
SSG's licence verbatim in `NOTICE`; the evaluator, tools and packaging are Apache-2.0. `LICENSE` says which is which.

StigReady is not affiliated with, or endorsed by, the Center for Internet Security (CIS) or the Defense Information
Systems Agency (DISA). The CIS section numbers and DISA ids here are the references SSG carries. These profiles are not
CIS Benchmarks or DISA STIGs, and are not certified by either.

## Qualification

These profiles are generated from StigForge role `debian13_cis` v0.3.58. They are role-validated against the ComplianceAsCode OVAL datastream and StigForge role metadata; StigReady does not build a hardened AMI for this operating system, so these profiles are not AMI-verified.
