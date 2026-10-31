# Fiserv RHEL CIS Custom Code

```text
ansible-lockdown role
        ↓
Skips 6.2.1.x / 6.2.2.x because:
    rhel10cis_syslog: rsyslog
        ↓
Fiserv Override Role (fiserv_cis_rhel_ansiblelockdown_v1 - Allow journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying)
        ↓
Applies:
    6.2.1.1
    6.2.2.2
    6.2.2.3
    6.2.2.4
        ↓
Callback plugin captures evidence
        ↓
Splunk upload
```
---

## RHEL10 CIS Benchmark v1.0.1 - tag 1.1.1 - 9/2/2026

These custom controls are enabled through variables in the **cis_rhel_main_v2** baseline files, for example:

```yaml
fiserv_rhel10cis_rule_6_2_1_1: true
```

Managed controls:
- `1.1.1.6 Ensure overlay kernel module is not available`
  - `Purpose: Ensure overlay kernel module is not available`
- `1.6.3 Ensure system wide crypto policy MACs are configured`
  - `Purpose: Ensure weak 128-bit MAC algorithms are disabled via a Fiserv-managed NO-WEAKMAC crypto policy module and DEFAULT:NO-WEAKMAC system crypto policy`
- `5.1.sshd_template sshd templates`
  - `Purpose: Ensure sshd controls are set via template sshd_config.d/01-fiserv-cis-ssh.conf`
  - `Rules: 5.1.5, 5.1.7, 5.1.8, 5.1.9, 5.1.10, 5.1.11, 5.1.13, 5.1.14, 5.1.16 - 5.1.22`
- `5.2.sudoers_template sudoers templates`
  - `Purpose: Ensure sudo configuration is managed via templates and sudoers.d drop-in files instead of lineinfile modifications to /etc/sudoers`
  - `Rules: 5.2.2, 5.2.3, 5.2.6`  
- `5.4.3.2 Ensure TMOUT is configured`
  - `Purpose: Ensure TMOUT is configured`
- `6.2.1.1 Ensure journald service is active`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `6.2.2.2 Ensure journald ForwardToSyslog is disabled`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `6.2.2.3 Ensure journald Compress is configured`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `6.2.2.4 Ensure journald Storage is configured`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `cis_6.3.x_auditd auditd rules and settings`
  - `Purpose: Manage CIS auditd controls using the remediation generated from the approved OpenSCAP CIS profile instead of the ansible-lockdown auditd implementation. Testing identified audit rule differences and missing coverage in the ansible-lockdown-generated rules, including missing required b32 rules for some controls. The OpenSCAP-generated remediation aligns the configured audit rules with the same CIS content used by the OpenSCAP compliance evaluator.`
  - `Rules: 6.3.1.1 - 6.3.3.34, 6.3.4.1 - 6.3.4.10`

---

## RHEL9 CIS Benchmark v2.0.0 - tag 2.4.0 - 9/2/2026

These custom controls are enabled through variables in the **cis_rhel_main_v2** baseline files, for example:

```yaml
fiserv_rhel9cis_rule_6_2_1_1: true
```

Managed controls:
- `5.1.sshd_template sshd templates`
  - `Purpose: Ensure sshd controls are set via template sshd_config.d/01-fiserv-cis-ssh.conf`
  - `Rules: 5.1.8 - 5.1.22`
- `5.2.sudoers_template sudoers templates`
  - `Purpose: Ensure sudo configuration is managed via templates and sudoers.d drop-in files instead of lineinfile modifications to /etc/sudoers`
  - `Rules: 5.2.2, 5.2.3, 5.2.6`
- `5.4.3.2 Ensure TMOUT is configuredd`
  - `Purpose: Ensure TMOUT is configured`
- `6.2.1.1 Ensure journald service is active`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `6.2.2.2 Ensure journald ForwardToSyslog is disabled`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `6.2.2.3 Ensure journald Compress is configured`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`
- `6.2.2.4 Ensure journald Storage is configured`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main cis ansiblelockdown is already applying`

---

## RHEL9 CIS Benchmark v1.0.0 - tag 1.3.4 - 9/2/2026

These custom controls are enabled through variables in the **cis_rhel_main_v2** baseline files, for example:

```yaml
fiserv_rhel9cis_rule_6_2_1_1: true
```
cis_5.2.sshd_template.yml
Managed controls:
- `4.2.1.5 Ensure logging is configured`
  - `Purpose: Ensure logging is configured via template 60-fiserv-cis.conf.js drop-in file instead of lineinfile modifications to /etc/rsyslog.d`
- `4.2.2.2 Ensure journald service is enabled`
  - `Purpose: Ensure journald service is enabled`
- `4.2.2.x journald_template journald templates`
  - `Purpose: Ensure journald configuration is managed through systemd drop-in files /etc/systemd/journald.conf.d`
  - `Rules: 4.2.2.3 - 4.2.2.5` 
- `5.2.sshd_template sshd templates`
  - `Purpose: Ensure sshd controls are set via template sshd_config.d/01-fiserv-cis-ssh.conf`
  - `Rules: 5.2.5 - 5.2.13, 5.2.5 - 5.2.20`
- `5.3.sudoers_template sudoers templates`
  - `Purpose: Ensure sudo configuration is managed via templates and sudoers.d drop-in files instead of lineinfile modifications to /etc/sudoers`
  - `Rules: 5.3.2, 5.3.3, 5.3.6`
- `5.6.3 Ensure TMOUT is configured`
  - `Purpose: Ensure TMOUT is configured`

---

## RHEL8 CIS Benchmark v4.0.0 - tag 4.1.1 - 9/13/2026

These custom controls are enabled through variables in the **cis_rhel_main_v2** baseline files, for example:

```yaml
fiserv_rhel8cis_rule_6_2_1_1_1: true
```

Managed controls:

- `1.1.1.6 Ensure overlay kernel module is not available`
  - `Purpose: Ensure overlay kernel module is not available`
- `1.3.1.3-1.3.1.5 selinux - requires these custom rules for rhel8 400, when running on a localhost, and python 3.9`
- `1.6.3 Ensure system wide crypto policy MACs are configured`
  - `Purpose: Ensure weak 128-bit MAC algorithms are disabled via a Fiserv-managed NO-WEAKMAC crypto policy module and DEFAULT:NO-WEAKMAC system crypto policy`
- `4.1.4-4.1.6 firewalld - requires these custom rules for rhel8 400, when running on a localhost, and python 3.9`  
- `5.1.sshd_template sshd templates`
  - `Purpose: Ensure sshd controls are set via template sshd_config.d/01-fiserv-cis-ssh.conf`
  - `Rules: 5.1.7, 5.1.9, 5.1.10, 5.1.11, 5.1.12, 5.1.13, 5.1.15, 5.1.16, 5.1.18, 5.1.19, 5.1.20, 5.1.21, 5.1.22, 5.1.23, 5.1.24`
- `5.2.sudoers_template sudoers templates`
  - `Purpose: Ensure sudo configuration is managed via templates and sudoers.d drop-in files instead of lineinfile modifications to /etc/sudoers`
  - `Rules: 5.2.2, 5.2.3, 5.2.6`
- `5.4.3.2 Ensure default user shell timeout is configured`
  - `Purpose: Ensure TMOUT is configured via /etc/profile.d/tmout.sh`
- `6.2.1.1.1 Ensure journald service is active`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main CIS ansible-lockdown is already applying`
- `6.2.1.1.4 Ensure journald ForwardToSyslog is disabled`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main CIS ansible-lockdown is already applying`
- `6.2.1.1.5 Ensure journald Storage is configured`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main CIS ansible-lockdown is already applying`
- `6.2.1.1.6 Ensure journald Compress is configured`
  - `Purpose: Allow this journald setting to run along with rsyslog rules that main CIS ansible-lockdown is already applying`
- `6.2.2.5 Ensure rsyslog logging is configured`
  - `Purpose: Manage /etc/rsyslog.d/60-fiserv-cis.conf through Fiserv custom code while preserving compatibility with the CIS ansible-lockdown role`
- `6.3.3.4 Ensure events that modify date and time information are collected`
  - `Purpose: Ensure the required audit rules for date and time modification events are consistently configured in the persistent audit rules and loaded audit configuration.`
