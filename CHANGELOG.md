# Changes to SUSE16-CIS-Audit

# Based on CIS SUSE Linux Enterprise 16 Benchmark v1.0.0

## CIS Benchmark 1.0.0
## December 2026 - QA fixes

- 1.6.2 crypto policy applied check
- 1.6.6, 1.6.7 effective SSH ciphers per back end, including the openssh scope
- 5.4.1.1-5.4.1.3 values checked against the benchmark ranges
- 6.2.1.2 syscall auditing not suppressed by a task,never rule
- 6.2.3.2 running rule accepts auid!=unset, -1 or 4294967295

## November 2026 - QA fixes

- vars: unused suse16cis_journal_* upload vars removed
- 1.1.1.x blacklist read from modprobe --showconfig
- 1.1.1.x module not loaded test added
- 1.1.1.4 hfs blacklist no longer matched by hfsplus
- 1.1.2.1.2-1.1.2.1.4 tmp.mount options from the last Options= line
- 1.1.2.x mount option tests skipped when the partition is not mounted
- 1.1.2.x fstab option patterns ignore commented lines
- 1.1.2.5.1 NIST800-53R5 meta key
- 1.2.1.3 repo files checked for repo_gpgcheck disabled
- 1.3.1.2 kernel command line checked for selinux=0 and enforcing=0
- 1.3.1.3 SELINUXTYPE pattern anchored
- 1.4.1 superusers accepts the quoted user
- 1.4.1 password_pbkdf2 regex closed
- 1.5.1-1.5.7 persistent value read from systemd-sysctl
- 1.6.3 missing sysconfig file tolerated
- 1.6.4 SHA1 matched anywhere in hash and sign
- 1.6.5 weak MAC test follows the benchmark
- 1.6.6 cipher pattern case-insensitive
- 1.6.7 chacha20-poly1305 title and pattern
- 1.7.1 vendor and runtime motd files checked
- 1.7.5 sshd banner directive matched case-insensitively
- 1.7.9 passes when no banner file is set
- 1.8.3 idle-delay 910-990 rejected
- 1.8.6 gdm and gdm3 custom.conf and daemon.conf scanned
- 2.1.3 kea package and kea-dhcp units checked
- 2.1.4 bind package name
- 2.1.7 openldap2_6 package name
- 2.1.18 apache2.socket mask test removed
- 2.1.20 skipped when suse16cis_gui is true
- 2.1.21 ports 25, 465 and 587 checked
- 2.3.1.1 chrony package test title
- 2.4.1.2 crontab 0600 or more restrictive
- 2.4.1.9 cron.allow 0640 or more restrictive
- 2.4.2.1 at.allow 0640 or more restrictive
- 3.1.1 disable_ipv6 patterns anchored
- 3.1.1 skipped when the kernel has no IPv6
- 3.1.2 wireless driver modules not loadable, not loaded, deny listed
- 3.2.x lsmod match anchored to the module name
- 3.2.x deny list checked with modprobe --showconfig
- 3.3.x sysctl tests check the effective systemd-sysctl value
- 3.3.1.1-3.3.1.5, 3.3.1.14, 3.3.1.15, 3.3.2.1, 3.3.2.2, 3.3.2.5, 3.3.2.6 gated on not suse16cis_is_router
- 3.3.2.x skipped when the kernel has no IPv6
- 4.1.x gated on suse16cis_firewall_package as well as suse16cis_firewall
- 4.1.4 no active zone reported as a failure
- 4.1.5 lo zone anchored, zone target ACCEPT checked
- 4.1.8 default zone anchored
- 5.1.x sshd -T checks anchored and case insensitive
- 5.1.2, 5.1.3 host keys from sshd -T checked for owner, group and mode
- 5.1.5 Banner read from sshd -T, sshd_config.d drop-in seen
- 5.1.7 ClientAlive values anchored, any value above 0
- 5.1.16 MaxAuthTries anchored
- 5.1.18 MaxSessions above 10 in config files fails
- 5.1.23 mlkem768x25519-sha256 required on OpenSSH 9.9 and later
- 5.2.2 Defaults lists accepted, !use_pty fails
- 5.2.5 grep without stray escape, vendor sudoers read
- 5.2.6 timestamp_timeout 0 to 15 accepted, default read from sudo -V
- 5.2.7, 5.4.1.x, 5.4.3.3 vendor file read when /etc file absent
- 5.3.2.1.2 unlock_time 0 or 900 and above
- 5.3.2.1.3 root_unlock_time 60 and above accepted
- 5.3.2.2.2, 5.3.2.2.3 low difok or minlen in any file fails
- 5.3.2.2.3, 5.3.2.3.1 any compliant minlen and remember accepted
- 5.3.2.3.x, 5.3.2.4.1-5.3.2.4.3, 5.4.2.2, 5.4.2.7, 5.4.2.8 skipped unless suse16cis_disruption_high
- 5.3.2.4.2 remember on any pam_unix line fails
- 5.3.2.4.3 yescrypt typo fixed
- 5.4.1.1-5.4.1.3 existing accounts checked per account, skipped unless force_user vars
- 5.4.1.5 existing interactive accounts checked for INACTIVE
- 5.4.1.6 password change dates compared as epoch seconds
- 5.4.2.1-5.4.2.3 any extra UID or GID 0 entry fails
- 5.4.2.4 locked root accepted
- 5.4.2.5 root PATH checked for empty, current and unsafe directories
- 5.4.2.6 root umask checked in effect and in .bash_profile and .bashrc
- 5.4.2.7 UID_MIN, nobody and suse16cis_system_users_shell used
- 5.4.2.8 unlocked accounts reported instead of written to a file
- 5.4.3.1 commented nologin lines ignored
- 5.4.3.2 TMOUT value, readonly and export checked across profile files
- 5.4.3.3, 5.4.3.4 umask group write fails
- 5.4.3.4 umask checked in every profile.d script
- 6.1.1 always included
- 6.1.1.3-6.1.1.5, 6.1.2.3 effective journald value checked
- 6.1.2.4, 6.1.2.10 grep output without file name prefix
- 6.1.2.6 forwarding target checked, skipped without suse16cis_remote_log_server
- 6.1.2.7 advanced imtcp syntax checked, skipped on log servers
- 6.1.2.10 skipped without suse16cis_remote_log_server
- 6.1.3.1 mode, owner and group of every /var/log file per benchmark class
- 6.2.1.3, 6.2.1.4 kernel command line checked without BOOT_IMAGE
- 6.2.2.2 max_log_file_action anchored
- 6.2.2.4 space_left_action anchored
- 6.2.3.9 every privileged binary checked on disk and loaded
- 6.2.3.13, 6.2.3.20, 6.2.3.21 gshadow, wtmp, btmp and faillock rules checked
- 6.2.4.1 missing log directory fails, log_group test removed
- 6.2.4.4 log file group ownership checked without relying on an audit group
- 6.2.4.8 audit tool mode 0755 or more restrictive
- 7.1.x file modes or more restrictive
- 7.1.10 opasswd.old checked
- 7.1.11, 7.1.12 mount points read with findmnt
- 7.1.13 unowned or modified SUID and SGID files reported
- 7.2.1 every account checked for shadowed password
- 7.2.2 empty password regex fixed
- 7.2.3 no temporary files
- 7.2.8, 7.2.9 limited to local interactive users, nologin and false shells excluded
- NIST meta: 1.8.6 SI-4, 4.1.1 and 4.1.2 CA-9, 6.2.4.1, 6.2.4.8 and 6.2.4.10 AU-3
- vars: disruption_high, system_is_ec2, force_user, log server, firewall package and journald keep-free values aligned with the role
- vars: unused suse16cis_ipv4_required, suse16cis_sshd_weak_ciphers, suse16cis_default_zone, suse16cis_nis_server, suse16cis_nis_mask removed
- run_audit.sh os metadata defaults when /etc/os-release is absent
- README goss documentation link updated

## September 2026

- 1.3.1.1 title no longer renders the whole vars map; the audit failed to parse
- 5.2.4 NOPASSWD entries for suse16cis_sudoers_exclude_nopasswd_list users accepted
- 6.2.1.3, 6.2.1.4 grub config checks accept the setting as the first token
- 6.2.1.4 audit_backlog_limit regex accepts every value from 8192
- sshd -T checks case-insensitive: 1.7.9, 5.1.7-5.1.11, 5.1.13, 5.1.14, 5.1.18, 5.1.23, 5.1.24
- 5.1.24 catches the [::] listen form
- 1.2.1.2 fails only on gpgcheck off or invalid values
- 2.1.21 inet_interfaces checked via postconf; passes without postfix
- 4.1.1 firewalld package checked; nftables mask assertion removed
- 4.1.4 checks active zones only, excluding lo and virbr
- 5.1.1 checks sshd_config.d *.conf files only, stdout negation now a pattern list
- 5.1.3 public key permission mask /133
- 6.2.3.1 accepts dir=/etc/sudoers.d with or without the trailing slash
- 6.3.2 cron file path no longer doubled
- 7.1.13 reports SUID/SGID files for review without failing
- 7.2.8 reads /etc/passwd instead of 59000 getent lookups
- 1.1.2.1.2 to 1.1.2.1.4 persistent options read from fstab or the tmp.mount unit

## August 2026 - QA findings remediation

- section 2.1: controls 2.1.11 to 2.1.22 carried the previous control's package and gate,
  every file remapped and 2.1.22 added
- section 1.8: all 7 files rewritten, bodies were one control out of step with the titles
- 1.8.3 contained a pattern and its own negation, so it could never pass
- 1.8.5 and 1.8.7 patterns were not /-delimited and matched as literal text
- 1.8.4 and 1.8.6 used an unescaped [org/...] character class
- 1.7.4, 1.7.5 and 1.7.6 rewritten, all three checked the wrong file
- 1.1.1.1/.3/.4/.5/.6 looked for "unblacklist", which modprobe never emits
- 1.2.1.2 had no stdout assertion, the command always exited 0
- 1.6.6 and 1.6.7 regexes were unterminated and matched as literal substrings
- 2.4.1.7 and 2.4.1.8 both pointed at /etc/cron.d
- 2.4.3.1 and 2.4.3.2 put find's expression before its paths
- 2.1.13 rsync socket test was indented into the service test
- 2.1.21 gate polarity was inverted and the postfix file is main.cf, not main.conf
- 2.3.1.1 now checks the chrony time source and OPTIONS=-u chrony
- 4.1.1 asserted iptables enabled and running in the nftables branch
- 4.1.4 grep -v passed whenever any zone was not ACCEPT
- 4.1.6 ipv6 test was indented into the ipv4 test, duplicating its keys
- 4.1.7 and 1.1.1.10 asserted /.+/ on output that is never empty
- 5.1.3 assigned keysperm and echoed keyperms
- 5.1.7 to 5.1.22 now read sshd -T, they checked sshd_config while the role writes drop-ins
- 5.4.1.6 compared dates as strings
- 5.4.2.2 used a substring and a character class, both always true
- 5.4.2.5 pattern matched a backslash, not a "." PATH entry
- 6.1.3.1 checked /var/log/apt on a zypper distribution
- 6.2.4.1 audited /var/log permissions instead of the audit log directory mode
- 6.3.3 aide.conf path is now a variable, autrace dropped
- 7.2.4 to 7.2.7 uniq -d had no sort, non-adjacent duplicates were missed
- toggles 1.2.1.5, 5.1.24, 6.1.2.9 and 6.3.3 enabled to match remediation
- suse16cis_desktop_required removed
- README and run_audit.sh typos

## August 2026 - Profile alignment and GDM gating

- 1.8.2 to 1.8.7 desktop_required gate removed, remediation gates on suse16cis_gui alone
- level gates and meta server/workstation aligned to the benchmark across 19 controls
  - lowered to level 1: 1.3.1.4, 1.8.1, 3.2.1-3.2.6
  - raised to level 2: 1.8.7, 2.1.20, 2.2.2, 5.3.2.1.3, 5.4.1.2, 6.2.4.1
  - workstation set to NA: 2.1.11, 2.1.20, 3.1.2
  - meta only, gate unchanged: 1.8.4, 1.8.6, 3.1.1
- 1.1.1.2, 1.8.4, 2.1.1, 2.1.2, 3.1.3 held at level_1, split-profile controls, do not re-raise
- CONTRIBUTING.md and README Contributing section added
- goss documentation links point at the krameff fork

## June 2026 - QA pass fixes

- Added CONTRIBUTING.md
- Updated .gitignore with full standard Lockdown pattern set

## v1.0.0 - 2026-06-10

- Initial SUSE16-CIS-Audit role based on CIS SUSE Linux Enterprise 16 Benchmark v1.0.0
