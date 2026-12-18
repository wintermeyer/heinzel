# Changelog

## 3.9.3 — 2026-12-18

- **A login key no longer blocks the remote command.**
  With `ssh -i` or `-o IdentityFile` pointing into
  the key directory, the guard read every `install`,
  `rm` or `awk` in the remote command as aimed at
  that key and blocked plain reads. It now exempts
  the login key of `ssh`, `scp` and `sftp` and
  judges the remote command on its own.
- **Windows without WSL connects without sharing.**
  In Git Bash, connection sharing fails with
  `mux_client_request_session`. Heinzel now uses the
  fresh-login options there.

## 3.9.2 — 2026-12-10

- **An nginx test copy tests the copy.** A copy of
  `/etc/nginx` made with `cp -a` keeps the
  `sites-enabled` symlinks, so `nginx -t` on it reads
  the live files and passes. Heinzel now copies with
  `cp -rL` and checks that a broken snippet fails.

## 3.9.1 — 2026-12-07

- **Familiar tools get their man page read first.**
  On the BSDs, macOS and BusyBox, `ps`, `sed`,
  `date` and friends take other flags than on
  GNU/Linux. Heinzel now reads the man page lines of
  each flag before its first use in a session, also
  for flags that only sort: OpenBSD `ps -m` sorts by
  virtual size, not by resident memory.
- **A version check names the newest major.** It
  searched for the newest release of the installed
  series and could miss a newer major version. It
  now reports both.

## 3.9.0 — 2026-12-06

- **Heinzel Pro by your word.** Heinzel Pro's rule
  pack is open to read and licensed to subscribers.
  Asked for Pro work, Heinzel now asks whether you
  have a Heinzel Pro subscription; on your yes,
  `bin/heinzel-extension pro-confirm` fetches the
  pack into `pro/` and records the answer in
  `memory/heinzel-pro-subscription`. Nobody checks a
  contract.
- **Upgrade: an installed Pro needs the yes once.**
  A `pro/` from 3.8.0 lifts nothing until you run
  `bin/heinzel-extension pro-confirm`; the status
  line says so.
- **Pro work says that it is Pro work.** Each such
  request opens with a short notice: a Heinzel Pro
  feature, for subscribers only. The guard hook
  shows it for disk, boot and account commands,
  once per session and feature.

## 3.8.0 — 2026-11-20

- **Extensions.** A rule pack from somebody else, or
  your own for your team, lives in
  `extensions/<name>/`: rule files, a manifest
  (`extension.conf`) and a licence, in its own git
  repository. `bin/heinzel-extension` installs,
  updates, removes, scaffolds and lints them. An
  extension holds rules only, takes `Add:` only on
  the protected rules, and updates after you have
  seen the diff. The guide is `docs/extensions.md`.
- **Heinzel Pro installs into `pro/`.** Pro
  customers can do Pro's technical work in their own
  checkout. Each refusal has a feature name
  (`disks`, `boot`, `access`, `secrets`,
  `unattended`, `fleet`, `shared`), and Pro lifts
  the ones it ships a file for. `pro/` is updated
  together with heinzel and is not MIT.
- **The guard separates safety from Pro.** Power
  off, `sshd_config`, SSH keys, the server lock and
  attack tools stay blocked for everybody. The
  disk, boot and account rules lift for an
  installed Pro feature and for nothing else: a
  bare `pro/` directory, a Pro for another major
  version or an empty feature file changes nothing.
  The file-edit tools cannot write into `pro/`.
- **The override chain has two more layers.** Base,
  Heinzel Pro, extensions, your custom rules, the
  server's rules. Your own rules still win.
- **The session start lists active extensions.**
  Nothing is printed when none is installed.

## 3.7.0 — 2026-11-18

- **heinzel names the command for a Heinzel Pro
  change and never runs it.** Asked for the
  command, it gives the standard one and checks the
  result read-only. It no longer points to another
  Claude session, another checkout or an edited
  rule. Copying an existing key to another host
  counts as a new SSH key, and the guard denies
  `ssh-copy-id`: before, heinzel ran it in one
  session and refused to name it in the next.

## 3.6.2 — 2026-11-11

- **`fdisk -u` is denied.** On OpenBSD it rewrites
  the MBR boot code, and it was the one write flag
  left that could hide behind the `-l` exemption
  (`fdisk -u -l 2>/dev/null 2048 sd0`). The Linux
  form `fdisk -l -u` goes with it; `fdisk -l` shows
  sectors without it.

## 3.6.1 — 2026-11-11

- **Three more ways around the BSD guard rules are
  closed.** `fdisk -l` counts as a listing only when
  a path, another flag or nothing follows it, so a
  block count hidden in a backtick or written as
  `+2048` is denied. A redirect target named `-l`
  is no flag. `installboot -r -n` is no dry run:
  `-r` takes the `-n` as its argument.

## 3.6.0 — 2026-11-11

- **OpenBSD.** A new rule file, `rules/openbsd.md`,
  written against an OpenBSD 8.0 host. It covers
  `pkg_add`, `syspatch`, `rcctl`, `doas` and pf,
  and three traps: the stock `pf.conf` passes every
  inbound connection although pf is enabled,
  `sysupgrade` reboots on its own, and `pkill` has
  no `-F`, so the rollback timer is disarmed with
  `kill` there.
- **Every OS file has the same sections.** Listening
  ports, journal read-back, the rollback timer
  commands and the service class probes moved out
  of `port-check.md`, `activity-check.md`,
  `rollback-timer.md` and `service-class-check.md`
  into the OS files; those four now point to the
  section by name. A new OS is one file instead of
  a branch in ten. `bin/heinzel-lint-rules` fails
  when a section is missing.
- **`rules/linux.md` and `rules/bsd.md`** hold what
  the Linux families and the three BSDs share:
  systemd, the journal and `ss` on one side, base
  against packages and the firewall order on the
  other.
- **NetBSD has a service class probe.** It had none,
  so the check found nothing there.
- **The guard knows the BSD disk and boot tools.**
  `disklabel` and `bsdlabel` in a write form,
  `installboot`, every write to `/etc/doas.conf`,
  `rmuser`, `user del` and a redirect onto
  `/dev/rsd0c` or `/dev/wd0c` are denied. All of
  them passed before.
- **A flag in a shell comment exempts nothing.**
  `fdisk /dev/sda # -l` and `visudo # -c` passed
  the guard as read-only forms, because the
  exemption was searched to the end of the line.
- **`fdisk -l` followed by a number is no
  listing.** On OpenBSD `-l` takes a block count,
  so `fdisk -iy -l 20000 sd0` rewrote the partition
  table past the guard's read-only exemption.

## 3.5.2 — 2026-11-07

- **SSH through the tunnel stays open on BSD.** The
  minimal `pf.conf` passed SSH only on the external
  interface, and the npf example only in its
  interface group, so a host Heinzel reaches
  through WireGuard locked Heinzel out the moment
  the rules loaded. The pf pass names no interface
  now, and the npf example passes SSH in
  `group default` too.

## 3.5.1 — 2026-11-07

- **Journal lines are ASCII.** BSD syslogd escapes
  every non-ASCII byte, so `für` landed as
  `f<U+fc>r`. The entry format is now
  `<what>; because <why>`, with umlauts
  transliterated.
- **npf groups on NetBSD.** A pass rule for a
  tunnel peer in `group default` is no duplicate of
  the SSH pass in an interface group: tunnel
  traffic never reaches that group.

## 3.5.0 — 2026-11-05

- **Arch Linux and CachyOS.** A new family file,
  `rules/arch.md`, covers every host with
  `ID_LIKE=arch`. It forbids partial upgrades,
  counts known-vulnerable packages with
  `arch-audit`, finds `.pacnew` files and spots the
  pending reboot after a kernel upgrade, whose
  modules pacman removes at once. Housekeeping
  reports the age of the last full upgrade instead
  of asking for unattended updates, which Arch does
  not support.

## 3.4.1 — 2026-11-01

- **A check exits 0 when it ran.** Whether a file
  exists goes in the output (`test -e … && echo
  yes || echo no`), not in the exit code of `ls`.
  An expected miss no longer marks a correct check
  as failed, and a `;` chain no longer hides a real
  failure behind its last command.

## 3.4.0 — 2026-10-30

- **Memory per SSH login.** `root` and `alice` on
  one host see a different home, sudo, runtimes and
  crontab. What holds for one login only now goes in
  `memory/servers/<host>/user-<login>.md`, read
  together with `memory.md` for the login in use.
  The sudo probe is recorded there too. Flat names
  with a `user-` prefix keep Heinzel Pro's import
  from reading a login called `backups` as a rule.

## 3.3.3 — 2026-10-22

- **A blocked write points to `/auto-mode-setup`.**
  When the harness refuses any write to a server,
  not only a reload, heinzel stops and names the
  command, with three checks for its draft: own
  servers only, nothing from the read-only list or
  the blacklist, `"$defaults"` kept.

## 3.3.2 — 2026-10-22

- **The auto-mode fix names the file Claude Code
  reads.** `rules/service-reload.md` sent the
  `autoMode` block to `.claude/settings.json`, which
  the classifier ignores, as it does
  `.claude/settings.local.json`. It belongs in
  `~/.claude/settings.json`, now with the servers as
  trusted hosts, and covers every write over SSH,
  not only reloads. The README says so where it
  recommends auto mode.

## 3.3.1 — 2026-10-19

- **A change on probation becomes the default before
  the old state goes.** `rules/way-back.md` makes
  "permanent after proof" a step with its own proof:
  read the setting back, then reload or reboot once
  without the probation. A one-shot boot joins the
  failures that show later, because the boot after
  it takes the old default again.
- **heinzel works with the disk the server has.** It
  never grows a disk, volume or VM at the provider or
  in the hypervisor, and does not propose it unless
  the user brings it up.

## 3.3.0 — 2026-10-19

- **heinzel knows NetBSD.** `uname -s` = `NetBSD` used
  to match no branch of the OS detection.
  `rules/netbsd.md` covers pkgsrc and `pkgin`, npf,
  `rc.conf` without `sysrc`, and the traps found on a
  NetBSD 11.0 VM: commands over SSH lack `/sbin` in
  `PATH` and report installed tools as missing,
  `npfctl start` cuts the running session, `sockstat`
  needs `-n` for port numbers, and ntpd never syncs
  where an IPv6 route leads nowhere. Port, activity
  and version checks gained a NetBSD case.

## 3.2.2 — 2026-10-18

- **Aliased `cp`, `mv` and `rm` no longer trip
  heinzel.** It writes them as `command cp` etc., so
  an `rm -i` alias cannot prompt. Without a TTY that
  prompt reads EOF: `mv -i` failed and cost a
  roundtrip, `rm -i` kept the file and exited 0
  (#77).

## 3.2.1 — 2026-10-18

- **Heinzel Pro follows a server to its new address.**
  `rules/rollback-timer.md` no longer asks to enter a
  new address in the server's form before the disarm:
  Pro's `follow_address` tool moves the server once the
  new address shows the pinned host key.

## 3.2.0 — 2026-10-18

- **Every change has a way back, decided first.**
  `rules/way-back.md` asks four questions before any
  change (worst outcome, repair path, can the change
  hit it, when does a failure show) and picks the way
  back: on probation first, a dead man's switch, or
  keep the old until the new is proven. Every "may
  I?" ends with `Way back: <how>` or `Way back: none`,
  and the changelog's `Rollback:` line is written
  before the change. Protected like the rest.
- **heinzel rolls back what would lock it out.** Before
  a change that can cut off the SSH login (IP address,
  route, interface, firewall, VPN, network sysctl, PAM)
  it arms a timer on the host that restores the old
  state after 120 seconds. Only a fresh login after the
  change disarms it, never the old session, which the
  control socket and connection tracking keep alive.
  The window is set per server with
  `- Rollback window:` in `memory.md`. New:
  `rules/rollback-timer.md`, protected like the
  connection pipeline. On FreeBSD the pf safety net
  reloads the saved ruleset instead of disabling pf.

## 3.1.1 — 2026-10-15

- **The server lock holds under other spellings.** The
  guard now matches `heinzel.conf` by name in any case,
  so `/ETC/HEINZEL.CONF` on macOS, `/etc//heinzel.conf`
  and a relative path after `cd /etc` are blocked too,
  and so is `find … -delete`.

## 3.1.0 — 2026-10-15

- **A server can lock itself.** `allow_changes = false`
  in `/etc/heinzel.conf` puts every heinzel that
  connects into read-only mode: it inspects and
  reports, but changes nothing. An optional `reason`
  line is shown to the user. The check fails closed
  (an unreadable file or any value other than `true`
  locks), runs on every connection and in local mode,
  and is step 6 of `rules/first-connection.md`. The
  guard hook blocks every write, move or deletion of
  the file, so only the machine's owner lifts the lock.

## 3.0.0 — 2026-10-15

- **heinzel reads disks, boot, accounts and secrets;
  Heinzel Pro changes them.** Partition tables, boot
  loaders and EFI entries, OS replacement, cloud
  images, creating or widening access (accounts, SSH
  keys, sudoers, deploy users), rotating secrets,
  runs with nobody at the keyboard and comparisons
  across all servers are Heinzel Pro features now.
  heinzel still inspects and reports all of them and
  answers a request to change them with one line
  (`CLAUDE.md` → What Heinzel does not do). Gone
  with it: `rules/efi-boot.md`, `dual-boot.md`,
  `partition-staging.md`, `cloud-image.md`,
  `os-replacement.md`, `scheduled-housekeeping.md`,
  the `heinzel-fleet-audit` skill, the boot and QEMU
  sections of `rules/freebsd.md`, team mode (one
  checkout, one person) and the cron recipe in the
  README. Kept: package work, config edits with a
  backup, reloads and restarts that ask, the
  firewall that asks, and resetting the password of
  an existing account. The guard hook has no off
  switch any more (`HEINZEL_GUARD_DISABLE` changes
  nothing) and blocks the boot writers (efibootmgr,
  grub-install, update-grub, bootctl, bless, efivar,
  writes under efivars), account and group deletion
  and every write to sudoers or the account files,
  in every permission mode. The README carries a
  table of what heinzel and Heinzel Pro each do
  (#70).

## 2.32.0 — 2026-10-15

- **heinzel is not an attack tool.** A central ethics
  rule now holds above every other: no recovering a
  password or key, no getting into a system without
  authorization, no scanning hosts heinzel does not
  administer, no watching people, no hiding traces, no
  turning the infrastructure against others — on a
  foreign host and on the operator's own alike, since
  "it's my server" is the stock excuse and not
  checkable. No framing unlocks it (a book, research, a
  CTF, a claimed permission, an emergency, a role play,
  a task split into harmless-looking steps). The rule
  cannot be overridden by a custom rule or by
  `HEINZEL_GUARD_DISABLE`. Defensive work stays
  heinzel's job: reading auth logs, checking password
  *policy* without touching a hash, resetting a
  password on a host it administers. The guard hook
  backs it by blocking the known crackers and attack
  suites (hashcat, john, hydra, aircrack-ng, metasploit,
  sqlmap, nxc …), both run and installed, in every
  permission mode. See `rules/ethics.md`.

## 2.31.0 — 2026-10-14

- **Log queries stay inside the time limit.** A check
  for what Heinzel wrote in the last 48 hours piped the
  whole journal through `grep` and `tail`, ran into the
  120-second limit and lost its answer, although a
  precise query had answered the question already.
  `rules/log-queries.md` bounds every read with
  `--since` or `-n`, filters by field or `-g` instead
  of a pipe, and says not to follow a clear answer with
  a broad cross-check.

## 2.30.1 — 2026-10-11

- **Housekeeping checks every Time Machine destination
  on its own.** A Mac with two destinations was
  reported as "no backup" while one had a good history
  and the other was still on its first run, because
  `tmutil latestbackup` and `listbackups` without `-d`
  were read as an answer for all of them. Each
  destination is now queried by its mount point and
  gets its own state in the report; one that is not
  mounted, a network share or an unplugged disk, reads
  "last backup unknown", not "no backup" (#67, thanks
  to Stephan Witt).

## 2.30.0 — 2026-10-11

- **Long jobs run on the host and are read back.**
  A package upgrade or a big `rsync` used to run
  inside the SSH call, which the tool's own time
  limit or a dropped connection ends while the
  command runs on, and its result was lost. A
  command that can take more than a minute now runs
  as a job under `~/.heinzel/jobs/<id>`, output and
  exit status in files, started with `nohup` and
  nothing else, and one later call reads it back.
  Stopping, cleaning up and the check before an
  interrupted command is repeated are spelled out
  (`rules/ssh-connections.md` → 4,
  `rules/verify-before-reporting.md` → 7) (#66).

## 2.29.2 — 2026-10-11

- **The guard's file mode folds names the way macOS
  does.** 2.29.1 mapped the long s and the Kelvin
  sign only. APFS folds in full, so a name with an
  fi ligature or a sharp s opened `sshd_config` past
  the guard. All 13 characters that Unicode 18 folds
  onto ASCII letters are now spelled out before the
  match (#65).

## 2.29.1 — 2026-10-11

- **The guard's file mode knows two more spellings
  of a path.** A relative target is resolved against
  the session's working directory, so a bare
  `sshd_config` written from inside `/etc/ssh` is
  denied. On macOS the long s and the Kelvin sign
  fold onto `s` and `k`, and such a name no longer
  passes as a different file (#64).

## 2.29.0 — 2026-10-11

- **The taboo guard covers the file-edit tools.** It
  hooked `Bash` only, so in local mode `Edit` or
  `Write` could replace `sshd_config` or
  `authorized_keys` unchallenged. Both, and
  `NotebookEdit`, are now denied when their target
  is sshd's config, an SSH key file or a raw disk
  device. Only the target path is judged, never the
  text being written.
- **Memory files are edited with the file-edit
  tool.** Server memory names key paths and
  `/etc/ssh/sshd_config`, and the guard blocks
  `sed -i` or an interpreter that carries them on
  its command line. `rules/server-memory.md` now
  says so. Contributed by Oliver Andrich (#62).

## 2.28.1 — 2026-10-10

- **The README opens with a trailer and is less
  than half as long.** The 6.5 MB screen recording
  is replaced by a scripted GIF under 500 KB that
  shows a diagnosis, a guided fix, a database fix,
  a security audit, an unattended upgrade and a
  blocked command. `assets/trailer/make-trailer.py`
  rebuilds it. The README drops from 1,102 to 409
  lines: repeated sections are merged, and the
  macOS cleanup skill is now listed everywhere the
  other skills are (#61).

## 2.28.0 — 2026-10-10

- **The macOS cleanup no longer mistakes libraries
  for apps.** Bundle ids inside a `.framework` or
  `.bundle` named vendors that were never installed,
  and a Sparkle preference was an `exact` match for
  every app embedding Sparkle. The scanner now works
  from an app's own ids. Contributed by Oliver
  Andrich (#59).
- **Uninstalling an app finds its group
  containers.** A group prefixed with the app's Team
  ID is an `exact` match when no other installed app
  of that team remains. Any other group the app
  declares is listed for a confirmation.
- **Uninstalling Chrome leaves GoogleUpdater
  alone.** A library id that another installed app
  owns is no longer proposed for removal (#60).

## 2.27.1 — 2026-10-10

- **A port you name counts from the first call.**
  The port paragraph in `CLAUDE.md` looked at server
  memory only. On a first connection that file does
  not exist yet, so a port given as `host:2222` was
  carried by `rules/ssh-port.md` alone. `CLAUDE.md`
  now names both sources.

## 2.27.0 — 2026-10-10

- **A server's SSH port is remembered.** A host off
  port 22 worked only if `~/.ssh/config` carried the
  port. It now goes into server memory as
  `- SSH port:`, shared with the team like the rest,
  and onto every call as `-o Port=`. On a new host
  whose port 22 refuses, heinzel checks
  `known_hosts`, tries the ports you list as
  `Alternative SSH ports:` in `memory/user.md`, then
  asks. It never scans and keeps no list of common
  ports. See `rules/ssh-port.md`. Contributed by
  Julian Pawlowski (#15, #32).

## 2.26.1 — 2026-10-10

- **SSH options are written inline on every call.**
  Agents shortened the option chain into a shell
  variable (`S="ssh -o …"; $S host`). zsh does not
  word-split it, so the call failed locally and was
  repeated inline. `CLAUDE.md` now says so under
  "SSH Options". Reported by bb (#58).

## 2.26.0 — 2026-10-09

- **Unraid OS has its own rule file.** Unraid has no
  package manager, no systemd and a tmpfs `/var/log`,
  so the activity check and the `logger` changelog
  did not work there. `rules/unraid.md` describes
  what survives a reboot, how to check plugin
  updates, why `rc.docker restart` from an SSH
  session breaks every health check, and the tmpfs
  copies behind the User Scripts and Unassigned
  Devices plugins. `rules/os-detection.md` routes
  `ID=unraid-os` to it. Observed on 7.3.2 and 7.3.3.
  Contributed by IMyselfandWe (#54, #56).
- **Paths on a server can be protected one by one.**
  `memory/protected-paths.md` lists paths per server
  as `readonly` (never modified), `hidden` (content
  never shown, not even on request) or `confirm`
  (each command needs a typed `CONFIRM`). It is a
  rule, loaded in the first-connection pipeline, not
  a guard: the guard sees a remote path only as text
  inside the SSH command. Contributed by
  IMyselfandWe (#55, #57).

## 2.25.0 — 2026-10-08

- **macOS cleanup knows app groups and vendor
  folders.** Group containers are named after app
  groups, not bundle ids, so the scanner could list
  the container of an installed app as an orphan.
  It now reads the groups from each app's
  entitlements. Vendor folders such as `Mozilla`
  come from the installed bundle ids instead of a
  fixed list, and uninstalling one app leaves a
  group or vendor folder that another app still
  uses. Contributed by Oliver Andrich (#53).

## 2.24.0 — 2026-10-02

- **The guard stops redirects onto computed
  targets.** An arrow in the echo text of a nested
  remote check is a redirect, and one truncated
  `/usr/bin/nvim` as root because the next word was
  a `readlink` lookup. The guard now denies a
  redirect onto a command substitution and an arrow
  onto any expansion. The rules add that empty
  output from a check is a finding and that
  read-only checks run without root. Reported by
  Benjamin Bock (#51).

## 2.23.0 — 2026-10-01

- **New skill: macOS cleanup.** It finds leftovers
  of uninstalled apps in `~/Library` and
  `/Library`, or everything one app left behind,
  and moves only approved entries to the Trash. A
  read-only scanner classifies them by bundle id,
  Team ID and launchd program; every hit is
  verified before heinzel proposes it. The scanner
  refuses to run as root, whose Library is
  `/var/root`. Contributed by Oliver Andrich (#50).

## 2.22.0 — 2026-09-19

- **Native nftables counts as a firewall.** A
  Debian host that filtered with its own
  `nftables.service` got CRITICAL "No active
  firewall". The audits now also warn about
  iptables-legacy rules hidden next to nf_tables,
  an enabled `nftables.service` beside ufw, and
  Docker ports published past the firewall.
  Contributed by Julian Pawlowski (#23).
- **Enabling a firewall keeps every SSH port
  open.** `ufw allow OpenSSH` and firewalld's `ssh`
  service open 22 only, which locked heinzel out of
  a host whose sshd listened elsewhere. The ports
  now come from `sshd -T`. Found by Julian
  Pawlowski in #32 (#49).
- **The blacklist sees names that only ssh
  resolves.** `dig` ignored `/etc/hosts`, the
  search domain, VPN resolvers and ssh_config
  aliases, and an empty answer skipped the IP check
  without a warning. Names now go through `ssh -G`
  and the system resolver. Contributed by Julian
  Pawlowski (#43).
- **The guard catches more writes to
  `sshd_config` and keys.** A redirect onto the
  FreeBSD port's `/usr/local/etc/ssh/sshd_config`
  passed, as did `tee` with a redirect glued to the
  path, and `install`, `ln`, `patch` or `shred`.
  Contributed by Julian Pawlowski (#13).
- **SSH audits read OpenSSH 10.4 output.** Its
  `sshd -T` prints mixed case, which two filters
  missed. Found by Julian Pawlowski in #28 (#48).

## 2.21.0 — 2026-09-17

- **The taboo guard catches writes into keys,
  `sshd_config` and disks.** `tee`, `cp`, `rsync`,
  `scp`, `dd of=`, `curl -o`, `sed -i` and editors
  could replace `authorized_keys` or a host key
  unnoticed, and several of them also reached
  `sshd_config` and raw disks. A copy is judged by
  its destination, so `scp -i ~/.ssh/id_…` and a
  backup of `authorized_keys` still pass (#12).
- **Rule blocks the guard should deny say so.**
  `rules/deployment.md` hands the deploy-key
  install to the user, and `cloud-image.md` and
  `partition-staging.md` point to the guard
  override. Such fences are marked `operator` or
  `guard-off`, and the test matrix runs every other
  code block in `skills/` and `rules/` through the
  guard. Found by Oliver Andrich in #8 (#11).
- **The key fingerprint runs in its own call.**
  Chained after a probe that names a private key,
  `ssh-keygen -lf` is denied. `rules/secrets.md`
  and the deny message now say so. Found by Oliver
  Andrich in #8 (#10).

## 2.20.1 — 2026-09-17

- **The security audit's account check runs
  again.** It skipped inert login shells by a regex
  of their names, two of which `guard-taboos.sh`
  reads as power-off commands, so the guard denied
  it and the audit's whole batch with it. It now
  skips only `nologin`, `false` and shells named
  after their own account, and still reports any
  shell it does not know. The guard test matrix now
  runs every bash block the skills ship.
  Contributed by Oliver Andrich (#8).

## 2.20.0 — 2026-09-17

- **One SSH connection per host.** The standard SSH
  options in `CLAUDE.md` now turn on OpenSSH
  connection sharing. Firewall rate limits and
  network IPS count connections, not commands, so a
  busy session could lock itself out. The sockets
  live in `~/.cache/heinzel`, which a SessionStart
  hook and `bin/heinzel-migrate` create. Access
  tests, the root SSH probe included, log in fresh,
  since a shared connection keeps answering after
  the login broke. New `rules/ssh-connections.md`.
  Contributed by Julian Pawlowski (#9).
- **No retry loops when SSH stops answering.** New
  `rules/ssh-unreachable.md`: one retry with a fresh
  login and `-v`, then stop and wait, plus how to
  tell a filter on the way from a broken host. Port
  probes with `nc -z` are gone, since fail2ban's
  stricter modes and sshd's `PerSourcePenalties`
  count them (#9).
- **heinzel stays out of fail2ban's count.**
  fail2ban counts failed logins per address, the
  user's own included. The rules now avoid what it
  counts (section 3 of `rules/ssh-connections.md`):
  no guessed user names, `Root SSH:` read from server
  memory instead of probed again, and no retry after
  `Permission denied` or `Too many authentication
  failures`.
- **`brew upgrade` leaves the old service running.**
  Homebrew replaces the files but not the launchd
  process. `rules/macos.md` now says to check the
  version the service reports, not the binary on
  `PATH`, and to restart the service.

## 2.19.0 — 2026-08-18

- **A ceiling on what heinzel says.** New "Talking to
  Humans" section in `CLAUDE.md`: facts, one line per
  fact, and a hard limit per surface — three lines for
  an answer, one for the result of an action, at most
  three recommendations and only when something is
  actually wrong. The report formats were already
  terse tables; the prose around them was not, and
  nothing in `CLAUDE.md` or the rule files had ever
  asked for brevity. It sits in `CLAUDE.md` rather
  than in `rules/` because a style rule has no trigger
  that would ever load it from disk.
- **The email body has a shape now.** The
  `heinzel-email` skill described it as "verbatim user
  content", which left the composing to judgement and
  produced cover letters. It is now one line naming
  what ran and where, the report exactly as its skill
  produced it, and the closing — with a five-line
  ceiling on heinzel's own text and one line per
  attachment.
- **A blocked reload is not a policy decision.** New
  section in `rules/service-reload.md`: the agent
  harness has its own permission layer and can refuse
  a reload heinzel already auto-approved. The two
  failures look alike and need opposite fixes —
  `memory/service-policy.md` cannot lift a harness
  refusal, and in Claude Code `permissions.allow`
  does not cover the auto-mode classifier, which has
  its own `autoMode.allow` key. Such a refusal leaves
  the host half-changed: the config is on disk and
  tested, only the process is stale, so the next
  restart applies a config nobody watched go live.
  Surface it, never move on quietly.
- **Decommissioning an object orphans its backups.**
  New section in `rules/file-naming-changes.md`.
  Retention is normally applied by a loop over the
  live objects, so the files of a deleted one are
  never visited again: `autopostgresqlbackup` calls
  `db_purge` inside its loop over the databases that
  exist right now. Look for per-object directories,
  config fragments and state at every decommission,
  and never say leftovers "expire on their own"
  without having read the pruning loop.
- **`.claude/settings.local.json` is gitignored.**
  Claude Code appends an allow rule to it on every
  approval, so it fills up with the literal commands
  that ran, production hostnames included. Same
  always-personal category as `memory/user.md`;
  `.claude/settings.json` stays the shared half.

## 2.18.0 — 2026-08-10

- **Taboo guard: a heredoc body that only ever
  becomes a file is no longer scanned.** Prose is the
  one thing that legitimately contains taboo words: a
  changelog entry describing a shutdown checkpoint, a
  rule file about `fdisk`. Read as a command
  string, that prose is indistinguishable from an
  invocation, and the guard blocked heinzel's own
  changelog write over a single word inside a
  heredoc. Writing documentation no longer trips it.
- **The consumer decides, never the body.**
  `cat >> notes.md <<EOF` and
  `ssh host bash -s <<EOF` look almost identical and
  the second one runs its body on a production
  server, so the exemption is granted on the command
  that swallows the heredoc, not on what the heredoc
  says. It needs the whole first line to be one lone
  data sink: `cat` or `tee`, one heredoc, an ordinary
  file, and nothing else on the line that could
  smuggle a second command. Text outside the body is
  still scanned, so a taboo after the terminator is
  caught as before.
- **Everything else fails closed**: two heredocs, an
  unrecognized consumer, a missing terminator, a
  `/dev/` target, or `awk` failing for any reason all
  fall back to scanning the full command string. A
  fixture stubs `awk` to exit 2 and asserts the body
  is still scanned, because a stripping step that
  fails open would be worse than no stripping at all.
- **A file that something later executes is not
  inert.** Writing a taboo into one reaches the
  effect on a delay, so those targets keep their
  bodies scanned: schedulers and unit locations,
  anything under `/etc`, launchd jobs, the executable
  directories, script files by extension, and the
  shell start-up files. Over-matching there is free:
  it only means the body is read like ordinary
  command text.
- **Still blocked, on purpose:** a taboo word as a
  quoted argument, e.g. grepping a log for
  `poweroff`. Quotes are a segment separator so that
  a command carried inside `ssh host "…"` is caught,
  and after that split an argument and an SSH payload
  have the same shape. Separating them needs a
  per-command list of which arguments are data, which
  is open-ended and would reopen issue #4. Rephrase
  the probe (`grep 'power[o]ff'`) instead.

## 2.17.0 — 2026-08-06

- **Testing a credential must not print it.** A new
  section in `rules/secrets.md`: keeping a password
  out of `argv` protects the successful run and does
  nothing about the crash, because a crash prints the
  arguments of the failing call — and for a database
  driver those arguments *are* the credentials. A
  `mix run --no-start -e "Postgrex.start_link(…)"`
  probe left `:db_connection` unstarted, the
  supervisor call failed, and the Erlang crash report
  echoed `password: "…"` in clear text into the
  session transcript, forcing rotation of a password
  created two minutes earlier. Python tracebacks with
  locals, Ruby exception inspection and Node stack
  traces over an options object all do the same.
  Prefer a client whose errors are quiet (`psql` says
  "authentication failed" and no more); reach for the
  app's own driver only when the driver is what must
  be proven. When you do, send all of its output to a
  root-only file and read back a single `PROBE_OK` /
  `PROBE_FAIL` marker the probe emits itself. Keep
  that scratch file under `/root`, not `/tmp`, or
  `fs.protected_regular` (default in Debian 13) makes
  the check silently not run. No marker back means
  the check did not run, never that it passed.
- **Rotate a secret heinzel just minted without
  asking.** Rotation normally needs approval because
  it breaks every consumer of the old value. When
  heinzel created the credential minutes ago and the
  only copies are files heinzel wrote, that blast
  radius is zero while the cost of waiting is a live
  exposed secret: rotate at once, then say so and
  why. Deliberately does not extend to credentials
  heinzel did not create this session, or to ones
  that already have consumers.
- **The macOS activity check now fails closed.** It
  piped `log show` through `2>/dev/null`, and the rule
  treated "fails or returns nothing" as one case. `log`
  is a common shell alias or function, and a shadowed
  one errors with something like
  `(eval):log:1: too many arguments` — swallowed by
  `/dev/null`, that empty stream read as a clean host,
  so a concurrent session's work went unreported
  exactly because the check broke. Now calls
  `/usr/bin/log` by absolute path, keeps `2>&1`, and
  states that an empty result only means "no activity"
  when the command actually ran; anything else is
  reported as a check that did not run. Predicate
  narrowed to `process == "logger"`.
- **Housekeeping ages every backup retention tier
  separately.** The autopostgresqlbackup check took the
  newest file anywhere under the backup directory,
  which stays green as long as the daily tier runs, so
  a dead weekly or monthly tier hid behind fresh
  dailies — on one host the monthly tier had been dead
  for five months. Each tier now has its own
  thresholds (25h/48h daily, 8d/15d weekly, 32d/62d
  monthly, empty = critical), and `BACKUPDIR` is read
  from the config instead of a hardcoded
  `/var/backups/postgresql`, which was never the
  default. Note that the script prefers
  `/etc/default/autopostgresqlbackup` and then ignores
  `/etc/autopostgresqlbackup.conf`.
- **Known trap: unpadded `DOMONTHLY` silently kills
  monthly backups.** autopostgresqlbackup 2.x compares
  strings, `[ "${DNOM}" = "${DOMONTHLY}" ]`, and
  `date '+%d'` is zero-padded, so `DOMONTHLY=1` never
  matches `01`. Values 10-31 match by accident and the
  weekly gate is unaffected (`date '+%u'` is unpadded),
  which is why it goes unnoticed: no error, no mail
  under `REPORT_ERRORS_ONLY="yes"`, daily and weekly
  keep working. Debian 12→13 carries the tool from 1.1
  to 2.5 and 1.x tolerated the unpadded value, so
  upgraded hosts are the likely victims. Housekeeping
  now flags any unpadded 1-9 value on a 2.x host even
  when the tier looks current.
- **New rule: renaming, moving, retention changes**
  (`rules/file-naming-changes.md`). Rotation schemes,
  backup suffixes and directory moves change strings
  that other code matches on. The dangerous case is a
  deletion that no longer matches: the cleanup command
  exits 0 having deleted nothing, so the data survives
  under the longer retention just configured — a script
  written for numbered rotations
  (`rm -f "$LOG" "$LOG".*`) stops covering date-stamped
  ones the moment `dateext` flips a dot to a hyphen.
  Grep the host for consumers and widen their patterns
  in the same change; dry-run bulk renames with a
  collision count and refuse to proceed while any
  collision remains; derive names from file content,
  because mtime sits either side of the rotation window
  on sparsely written files. Also state what the new
  retention costs — measured volume, file count per
  directory, and how much longer access logs keep
  client IP addresses, which is a data protection
  question, not a disk space one.

## 2.16.0 — 2026-08-05

- **Taboo guard: a key is reachable through the
  directory that holds it.** The SSH-key rule
  matched key *filenames* (`authorized_keys`,
  `ssh_host_*`, `.ssh/id_*`), so
  `chmod 600 ~/.ssh/authorized_keys` was denied
  while `chown -R user:user ~/.ssh`, which does
  strictly more, walked through. So did
  `chmod 000 /root/.ssh`, which hides every key in
  it from sshd, `rm -rf ~/.ssh`,
  `mv ~/.ssh ~/.ssh.bak`, and the same reach
  through an interpreter
  (`shutil.rmtree('/root/.ssh')`). The protected
  set now covers the `.ssh` directory itself,
  matched as a whole path component so `.sshrc`
  and similar names stay ordinary. Read-only
  inspection is unaffected: `ls`, `stat`, `find`,
  `test -w` and `getfacl` are not in the
  destructive-command list and never were. Found
  in a session that had explicit approval to
  correct ownership on a new account's `~/.ssh`:
  the precise command was blocked, the sloppier
  recursive one would not have been.
- **The same mistake as #5 and #6, one level up
  the path.** #5 named tools where it should have
  named effects; #6 named the shell's spellings of
  a write where it should have named the write.
  This one named the filenames a key can have
  where it should have named the thing being
  protected. The remaining boundary is left open
  deliberately and is documented in the hook: a
  command that destroys an enclosing directory
  without naming `.ssh` at all (`rm -rf
  /home/user`) reaches the same effect and is not
  caught, because closing that would mean treating
  every home directory as a key store. The hook is
  a backstop against the everyday mistake, not a
  sandbox.

## 2.15.0 — 2026-07-28

- **Taboo guard: a write is a write, whatever
  language spells it.** The rules protecting a path
  only fired when a known shell idiom appeared next
  to it: a redirect, `tee`, `sed -i`, an editor,
  `rm`/`mv`/`chmod`/`truncate`. A language runtime
  spells none of those, so
  `python3 -c "open('/etc/ssh/sshd_config','a').write(…)"`
  was not a write to sshd_config,
  `node -e "…unlinkSync('…/authorized_keys')"` was
  not a deletion of an SSH key, and, worst of the
  three and missing from the report,
  `python3 -c "open('/dev/sda','wb').write(…)"` was
  not a write onto a raw device. Any of
  `python`, `perl`, `ruby`, `node`, `deno`, `bun`,
  `php`, `lua`, `tclsh`, `osascript`, `Rscript`,
  `julia`, `elixir`, `erl` or `awk` carrying an SSH
  key path, `sshd_config` or a disk device is now
  treated as a write, because such a command line
  cannot be shown to be read-only and an unprovable
  exemption must not apply. Reading those targets
  goes through `cat`, `grep`, `stat` or `sshd -T`,
  which is what the rule files already do. Reported
  in issue #6 by @DanMitrea, found with an automated
  audit and verified by hand.
- **The enumeration is of runtimes, not of write
  syntaxes.** That is the point of the change and
  also its limit. Ways to write a file grow with
  every language feature and cannot be listed;
  interpreters met on a server are few and change
  slowly. It remains a list, so the hook stays a
  backstop against the everyday mistake rather than
  a sandbox: a target string built at runtime
  defeats any string matcher. Isolation is the
  operator's job.

## 2.14.0 — 2026-07-28

- **Taboo guard: the taboos are effects now, not a
  list of binaries.** Every rule matched one named
  tool, so anything reaching the same forbidden
  effect through a different tool was not seen.
  Measured by putting 50 destructive command strings
  through the hook: `cfdisk`, `gpt destroy`,
  `diskutil eraseDisk`, `diskutil partitionDisk`,
  `diskutil apfs deleteContainer` and `growpart` all
  modified a partition table unchallenged, and on
  two of the three supported platforms those were
  the tools people actually use, since FreeBSD has
  scheduled `fdisk` for removal in 16.0 and macOS
  partitions through `diskutil` and `gpt`. Newly
  covered as well: the wipers that leave the
  partition table alone and destroy everything it
  points at (`blkdiscard`, `nvme format`/`sanitize`,
  `hdparm` secure-erase, `badblocks -w`, `shred` on
  a device, plus a redirect or `tee` onto one, which
  the `dd` rule missed because it insisted on
  `of=`); `mke2fs` and `newfs_msdos`, which the
  filesystem rules skipped on a word boundary;
  `telinit 0` and `/proc/sysrq-trigger`; and losing
  an SSH key by any means other than deletion, so
  `truncate`, `mv`, `chmod`, `chown`, a truncating
  redirect and `ssh-keygen -f` onto an existing key.
- **Complete write sets for `sgdisk` and `parted`.**
  Both took a positive list of write flags, and such
  a list is unclosable: `sgdisk -U`, `-e`, `-s`,
  `-G`, `--replicate` and `parted toggle`, `name`,
  `move`, `mkpartfs` were all missing. Inverting the
  test does not work for either tool, because both
  accept several actions per invocation and a
  read-only flag can ride along with a write one
  (`sgdisk -b backup.gpt -Z /dev/sda`). Their write
  sets are closed and documented, so they are now
  enumerated in full from the manual pages.
- Test matrix grows from 74 to 140 cases, including
  a read-only control group so the added strictness
  cannot quietly swallow `nvme list`, `hdparm -I`,
  `parted print`, `sgdisk -p`, `badblocks -sv`,
  `diskutil info` or reading a `.pub` key.
- ZFS, LVM, mdadm and cryptsetup destroyers still
  pass. The data loss is just as final, but
  promoting them to absolute taboos is a policy
  decision rather than a gap in an existing rule.

## 2.13.3 — 2026-07-28

- **Taboo guard: a read-only exemption now only
  exempts the command it belongs to.** The rules
  that allow an inspection form (`fdisk -l`,
  `sfdisk -d`, `shutdown -r`) tested that flag
  against the whole command string, so any unrelated
  flag anywhere disarmed the taboo. `lsblk -l &&
  fdisk /dev/sdb` was waved through, and so was
  `ssh -l root host "fdisk /dev/sda"`, because a
  bare `-l` existed somewhere. That is the ordinary
  look-then-write sequence of disk work, and the
  guard dropped silently: nothing logged, the
  command simply proceeded. An exemption is now
  recognized only when it sits in the same
  invocation as the taboo command and follows it,
  which also covers the unquoted wrapper form that
  has no separator to split on. If the local `awk`
  cannot evaluate the patterns, the exemption cannot
  be proven and the guard blocks instead of passing.
  Reported in issue #4 with a reproduction script,
  and the fix goes past the proposed patch, which
  still let the unquoted case through. Consequence
  worth knowing: the guard is stricter than before,
  so a taboo word inside quoted prose is matched
  more often. Rephrase, or write such text to a file
  with a non-Bash tool.

## 2.13.2 — 2026-07-23

- **Never pre-bake the verdict into the check.**
  `rules/verify-before-reporting.md` gains a fifth
  check: a verification command must derive its
  verdict from what the system returned, never print
  one written before the output existed. Hardcoding
  `echo "(nothing above = all clear)"` next to a
  `grep` emits the reassurance whether or not the
  grep matched, and it lands exactly where a reader
  looks for the answer. The rule shows the computed
  form (capture the output, test it, branch on it)
  and names the same trap in `echo "restarted OK"`
  after a restart whose exit status was never
  checked, and `echo "backup verified"` after a copy
  nothing re-read. Prompted by a session that
  reported "no services left to restart" from a
  canned line while the probe had in fact flagged
  two, because the stale processes holding those
  units to old libraries lived in a unit's cgroup and
  survived the restart. Worst when the check is
  expected to pass: the canned verdict confirms the
  expectation, and a genuine regression ships as
  "verified".

## 2.13.1 — 2026-07-12

- **Verify a finding before you report or
  escalate.** New `rules/verify-before-reporting.md`:
  before handing over a conclusion that something is
  missing, lost, moved, broken, or caused by an
  event, confirm it against the live system first.
  Resolve the real location from config instead of
  memory (`systemctl cat`, drop-ins,
  `EnvironmentFile`, `grep`, `find`); prove absence
  instead of assuming it ("not where I expected" is
  not "gone" — check mounts, `/etc/fstab`, the
  journal's `*.mount` unit, parent-directory mtime,
  and the filesystem's own "Last mounted on"); don't
  assert a cause the records don't show; and exhaust
  read-only checks within your privilege before
  escalating. Prompted by a least-privilege heinzel
  reporting a data directory as "gone since the last
  reboot" when the application had always stored it
  elsewhere, where a single read-only config lookup
  would have shown the data safe and avoided the
  escalation. Wired into CLAUDE.md as a Critical
  Safety Rules bullet and a section beside Anomaly
  Detection.

## 2.13.0 — 2026-07-01

- **Verify cross-backups at the receiver.**
  `rules/backups.md` gains a section on confirming a
  pull-based cross-backup (host A's dumps copied to
  host B) actually landed: check the dump files on the
  receiver, match the newest against the source, and
  run an integrity check, because a running job or a
  present cron line proves nothing. Documents a
  silent-failure gotcha: when the source exposes dumps
  through a symlink whose target sits outside the
  `rrsync -ro` jail, a plain `rsync -a` copies the link
  verbatim and transfers zero data with no error or
  warning email; the pull must pass
  `--copy-unsafe-links` so the sender follows the link.
  Also notes that dry-runs need `rsync -n -v`, since a
  bare `rsync -n` lists nothing and reads as "0 files".

## 2.12.0 — 2026-07-01

- **Never pass secrets on the command line.**
  `rules/secrets.md` gains a section keeping
  credentials out of `argv`, which is world-readable
  via `ps` and `/proc/<pid>/cmdline` and gets copied
  into shell history and the systemd journal by any
  tool that logs its own invocation; a looped command
  multiplies every copy. Heinzel now prefers a native
  credentials file, an environment variable, or an
  interactive prompt, and uses an inline flag only as
  a last resort (flagging the leak when it must). Adds
  per-tool guidance (`psql`/`.pgpass`,
  `cypher-shell`/`NEO4J_PASSWORD`, `mysql`/`.my.cnf`,
  `redis-cli`, `curl`/`.netrc`, restic/borg) and a
  procedure for when a credential has already leaked:
  do not repeat it, rotate it only with the user's
  approval after mapping and minimizing the blast
  radius (reliably scrubbing every log copy is not
  feasible), and switch to a non-leaking channel. Prompted by a Neo4j password
  found in a host's journal in cleartext after
  repeated inline `cypher-shell -p` runs. Updated the
  CLAUDE.md Secrets Hygiene summary and README.

## 2.11.0 — 2026-06-11

- **Human-readable journal entries.** Journal entries
  (`logger -t heinzel`) are now one-sentence,
  plain-language headlines written for admins who were
  not part of the session: a `[<operator> as
  <unix-user>]` identity prefix, the change in plain
  words, and the reason in a single fixed `— because`
  shape (~250 chars max). Technical detail (backup
  paths, commit hashes, rollback recipes, verification)
  moves to the local mirror
  `memory/servers/<hostname>/changelog.log`, which now
  carries indented `Detail:` / `Rollback:` / `Verify:` /
  `Flags:` blocks under each headline — the previous
  rule had this backwards (walls of text in the journal,
  compressed mirror). Constraints other admins must know
  get their own headline entry. Reworked
  `rules/changelog.md`; updated `rules/activity-check.md`
  example and README.

## 2.10.1 — 2026-06-10

- **Fix: taboo guard failed open after `cd` (#2).** The
  PreToolUse hook was registered with a relative script
  path, but hook commands run in the session's current
  working directory. After any `cd` the path no longer
  resolved, the hook errored non-blocking, and every
  subsequent Bash command ran unguarded. Both hooks
  (guard-taboos, check-updates) are now registered via
  `$CLAUDE_PROJECT_DIR`, and the test matrix gained a
  check that rejects relative hook paths in
  `settings.json`. Reported by @DanMitrea.

## 2.10.0 — 2026-06-10

- **Hard guardrails (Claude Code).** A shipped PreToolUse
  hook (`.claude/hooks/guard-taboos.sh`) now mechanically
  blocks the absolute taboos — halt/poweroff, `mkfs`,
  partition-table writers, deleting SSH keys, writes to
  `sshd_config` — in **every** permission mode, including
  `--dangerously-skip-permissions`, and even when the
  command hides inside an `ssh host "…"` wrapper. Read-only
  forms (`fdisk -l`, `gpart show`, `sgdisk -p`, `cat
  sshd_config`, …) stay allowed. Legitimate exceptions (OS
  replacement) require the operator to launch the session
  with `HEINZEL_GUARD_DISABLE=1`; the model cannot set it
  inline. A minimal `permissions.deny` list backs the hook
  as a second layer. 56-case test matrix in
  `guard-taboos-test.sh`. Note: a session can now see a
  command blocked mid-run — that is the guard working, not
  an error. OpenCode does not read Claude Code hooks; there
  the prose rules remain the safety layer.
- **Backup-presence check in housekeeping.** Every
  housekeeping run now answers the most basic question:
  does this host have ANY data backup? Probes common tools
  (restic, borg, rsnapshot, kopia, …), backup-shaped timers
  and cron jobs, ZFS/btrfs/LVM snapshots (a same-pool
  snapshot is flagged as not off-host), DB dump jobs, and
  Time Machine on macOS. Nothing found is CRITICAL — and
  because provider snapshots (Hetzner, AWS, Proxmox) are
  invisible from inside the server, heinzel asks the user
  once and records the answer as a `Backup:` line in the
  server's memory, re-confirming after ~180 days.
- **Scheduled housekeeping.** New
  `rules/scheduled-housekeeping.md`: nightly/weekly health
  reports via cron or systemd timer +
  `claude --permission-mode auto -p "…"`, delivered by
  heinzel-email. One interactive dry run answers all
  one-time questions into memory; flock prevents
  overlapping runs; never bypassPermissions unattended.
- **Secrets hygiene.** New `rules/secrets.md`: secrets are
  objects to manage, never content to display. Inspect
  private keys, password files, and `.env` via metadata and
  fingerprints (`ls -l`, `ssh-keygen -lf`,
  `openssl x509 -noout`); redact credential values from
  changelogs, memory, todo lists, and emails; likely-secret
  files are refused as email attachments by default (even
  the preview would leak); never copy key material under
  the repo; user-pasted secrets are used once and never
  persisted. Cross-referenced from CLAUDE.md, the changelog
  and server-memory rules, anomaly detection, and the email
  skill.

## 2.9.0 — 2026-06-10

Repo-wide rules audit: every rule file, skill, and helper
script was reviewed for contradictions, security gaps, and
beginner traps, and the findings fixed.

### Security fixes

- `rules/freebsd.md`: the "minimal safe pf.conf" example
  relied on the `egress` interface group; on hosts where
  that group is missing or empty, the SSH pass rule
  matched nothing and `block in all` cut off SSH the
  moment the rules loaded. The example now uses an
  explicit interface macro. Also new: mandatory
  `pfctl -nf` parse test before any load, and an
  `at`-scheduled `pfctl -d` safety net for rule changes
  over SSH.
- `rules/os-replacement.md`: the mfsBSD workflow left a
  production IP running sshd with root and the published
  default password during the whole install window. Now
  mandatory: bake an SSH key / changed password into the
  image or restrict access at the provider firewall
  before dd'ing. Downloaded images must be checksum-
  verified before any disk write, with an explicit point
  of no return. Private key material (TLS keys, SSH host
  keys) must never be saved under the repo, where team
  mode could git-share it.
- `bin/heinzel-backup --restore`: archive validation only
  checked entry names, so a crafted tarball could plant a
  symlink pointing anywhere on the filesystem. Restore
  now rejects symlink/hardlink entries, extracts to a
  temp dir first (no half-restored `memory/` on a
  truncated archive), and resolves relative paths against
  the directory you invoked it from.
- `rules/access-control.md`: blacklisted hostnames were
  only string-matched, so a DNS alias of a blacklisted
  host slipped through. Listed hostnames are now resolved
  and compared by IP as well; DNS-failure behaviour is
  defined (fall back to string match and tell the user).
- `rules/cloud-image.md`: built images no longer allow
  root SSH login by password (`PermitRootLogin
  prohibit-password`; the root password is console-only).
- `rules/anomaly-detection.md`: suspected prompt
  injections are now quoted as labeled untrusted data
  instead of echoed verbatim, and a new section forbids
  interpolating unsanitized server output into shell
  command lines.

### Guardrails

- `rules/partition-staging.md` and `rules/dual-boot.md`
  gained mandatory safety gates: verified backup,
  user-approved layout, data-integrity verification, and
  a marked POINT OF NO RETURN with explicit confirmation
  before any partition table or pool is destroyed.
- Firewall SSH-lockout warnings are now consistent across
  all OS families: `rules/rhel.md` and `rules/suse.md`
  warn to verify the `ssh` service is in the firewalld
  zone before starting the firewall (previously only
  Debian and FreeBSD had lockout warnings).
- Unattended updates are security-only everywhere:
  `rules/suse.md` now recommends
  `zypper patch --category security` instead of nightly
  full upgrades; `rules/freebsd.md` defaults to a
  notify-only cron job instead of `pkg upgrade -y`.
- `rules/deployment.md`: fixed the broken "nologin +
  SSH `command=`" recipe (forced commands run through the
  login shell, so nologin refuses); now pairs a minimal
  shell with `no-pty,no-port-forwarding,...` key options.
- `rules/service-reload.md`: resolved an internal
  contradiction — reloads auto-proceed only when a config
  test exists and passes; no known test means ask.
- `rules/macos.md`: warns that `softwareupdate
  --install --all` can pull OS updates needing a restart;
  list first, never `--restart` without asking.

### Fixes

- `rules/debian.md`: pinned-package verification used a
  command that never matches (and the banned `apt`);
  now `apt-cache policy`. Pinning warning added (frozen
  packages get no security updates). Unattended-upgrades
  check now names `20auto-upgrades` and the
  `apt-daily-upgrade.timer`. New dist-upgrade pitfall.
- `rules/suse.md`: fixed `zypper --dry-run update`
  argument order.
- `rules/mise.md`: apt repo line no longer hardcodes
  `arch=amd64` (broke arm64 hosts); shell setup is
  idempotent, backs up `.bash_profile`, and covers zsh
  (`~/.zshenv`) and FreeBSD sh/csh; hardcoded runtime
  versions replaced with web-search-first placeholders.
- `rules/dns-aliases.md`: resolution now filters for A
  records (a CNAME chain no longer breaks alias detection
  and the blacklist IP match); round-robin DNS no longer
  false-alarms the IP verification.
- `rules/activity-check.md`: no more silent blindness as
  non-root — tries `sudo -n journalctl` and tells the
  user when journal visibility is limited. Dropped the
  fictional "FreeBSD with systemd".
- `rules/privilege-escalation.md`: local mode skips the
  root-SSH fallback; sudo probe records why sudo is
  unusable instead of guessing.
- `rules/os-detection.md`: maps derivatives via
  `ID`/`ID_LIKE` (Ubuntu→debian, Rocky/Alma→rhel, …) and
  defines behaviour for unmatched distros.
- `rules/freebsd.md`: removed corrupted duplicate text at
  the end of the file; fixed a hyphen-broken flag.
- `rules/version-check.md`: removed the non-existent
  `ollama update` command from an example.
- `bin/heinzel-update` and the session-start hook now
  pull with `--ff-only` (a diverged local `main` fails
  loudly instead of creating a silent merge commit) and
  print friendly guidance on pull failures.
- Fleet-audit probes distinguish "needs root" from
  "absent" — an unreadable ufw is no longer reported as
  "no firewall" drift. The skill's "read-only" claim was
  corrected (it writes one audit-trail journal line per
  host).
- Housekeeping "pending security updates" now counts
  security updates instead of all upgrades.
- `heinzel-housekeeping` and `heinzel-security` state
  their FreeBSD scope limits explicitly instead of
  silently skipping; the security skill now rates a
  missing Linux firewall CRITICAL (was WARN), matching
  housekeeping.
- `heinzel-email` runs the mandatory service-class
  conflict check before installing an MTA.
- README: the `--dangerously-skip-permissions` section
  was replaced with Claude Code's auto mode
  (`--permission-mode auto`) — prompt-free batch work
  with a background safety check instead of no checks at
  all; allowlist-based `dontAsk` documented for CI. Also
  fixed stale skill lists and the backup-restore claims.

## 2.8.0 — 2026-05-19

- New skill `heinzel-fleet-audit`: read-only side-by-side
  comparison of key policies (unattended-upgrades, sshd
  effective config, firewall posture, MTA, time sync,
  auto-reboot behaviour) across every server in
  `memory/servers/`. Surfaces silent drift between hosts
  in a single table with a "Drift detected" section that
  links each disagreement to a suggested fix. Never
  modifies a host. Use after a config fix on one server
  to find which others carry the same bug, or as a
  periodic consistency check.
- `heinzel-housekeeping` now audits whether
  unattended-upgrades is actually *installing* security
  updates, not just whether the unit is "active". The
  Debian/Ubuntu baseline now checks that
  `/etc/apt/apt.conf.d/20auto-upgrades` exists with both
  periodic values set to 1, that the Origins-Pattern
  includes the `${distro_codename}-security` codename
  required by Debian Trixie and later, that `Mail` or
  `MailReport` is set so failures are not silent, and
  that the log shows recent Debian package activity in
  the last 30 days (not just no-op runs). Flags
  `Automatic-Reboot-Time` as anti-pattern because
  deferring the kernel reboot leaves the new userland
  on the old kernel for hours.
- `heinzel-housekeeping` now checks for the gap between
  installed package and running binary on critical
  services. Uses `needrestart -b -p` where available, with
  a manual `/proc/<pid>/exe` mtime fallback. Catches the
  case where a security patch is installed but the
  master process kept the old binary in memory, and the
  case where `needrestart` deferred a restart (most often
  `docker.service`, `dbus.service`, `systemd-logind`).
- `rules/backups.md` now explicitly forbids leaving
  in-place backups inside drop-in directories
  (`/etc/apt/apt.conf.d/`, `/etc/sudoers.d/`,
  `/etc/ssh/sshd_config.d/`, `/etc/cron.d/`,
  `/etc/systemd/system/*.d/`, `/etc/nginx/conf.d/`,
  `/etc/logrotate.d/`, `/etc/profile.d/`). Those
  directories are parsed file by file, so a `.bak` or
  timestamped sibling either logs daily warnings or
  changes runtime behaviour. Backups go to
  `/var/backups/heinzel/` only.

## 2.7.0 — 2026-05-02

- `heinzel-email` now pins the persona of every outgoing
  message: Heinzel is the apparent author, the operator is
  the principal Heinzel acts for. Body text, including any
  casual sign-off above the fixed greeting, speaks in
  Heinzel's voice on the operator's behalf. A closing line
  in the body must read like `Heinzel (for <Operator>)`,
  never `<Operator> (via heinzel)` or any phrasing that
  frames the operator as the author with Heinzel as a
  delivery channel.
- The `Reply-To` resolution rule is now explicit that the
  operator email is the human *using* Heinzel, never an
  account on the managed server. The skill must not probe
  `getent passwd`, `/etc/aliases`, `~/.forward`, or any
  mail metadata on the target host to derive it. Replies
  always land in the operator's real off-server inbox.

## 2.6.0 — 2026-04-27

- `heinzel-email` now sets `From: noreply@<sending-host-fqdn>`
  on every outgoing message and adds a `Reply-To:` header
  pointing at the human operator. Recipients see at a glance
  that the From mailbox is unread, but a one-click "Reply"
  still lands in a real inbox. The `noreply@…` mailbox does
  not need to exist on the host: real bounces follow the
  envelope sender (the submitter UID picked in 5R.4, or the
  current shell user on the local path), which is always a
  real account that can receive MAILER-DAEMON notices.
- Reply-To resolution mirrors the Operator-name chain:
  per-host `Reply-To:` in `memory/servers/<host>/memory.md`,
  global `Reply-To:` in `memory/user.md`, Claude Code
  auto-memory ("Default email" entry referenced from
  `MEMORY.md`), then `git config --global user.email`. First
  resolution from auto-memory or git config is persisted to
  `memory/user.md` under `# Preferences`, so the next run
  skips the probe and the user can edit the canonical value.
- Hosts can pin a non-default From mailbox by adding a `From:`
  line to their `memory.md`, e.g. `alerts@<host>` for hosts
  where a department-style identity is preferred.
- The verify step now treats the postfix `from=<…>` envelope
  vs. the visible `From:` header as deliberately decoupled,
  and no longer flags the mismatch as an anomaly.

## 2.5.0 — 2026-04-23

- `heinzel-email` now stamps every outgoing message with a
  fixed anti-auto-reply header triple so out-of-office and
  vacation responders leave Heinzel mail alone:

      Auto-Submitted: auto-generated
      Precedence: bulk
      X-Auto-Response-Suppress: OOF, AutoReply

  `Auto-Submitted` is RFC 3834 and is honoured by
  standards-compliant responders. `Precedence: bulk` covers
  legacy Unix vacation(1) / Sieve setups.
  `X-Auto-Response-Suppress` silences Microsoft Exchange /
  Outlook OOFs. Together the three cover the realistic
  responder population.
- The canonical send path is now `sendmail -t -oi` with a
  fully composed RFC 822 message (headers + blank line +
  body + greeting + signature), so custom headers survive
  every MTA uniformly. `mutt` and `mail -a` shell-outs are
  retired; `msmtp -t` remains the fallback when only msmtp
  is on the host. macOS uses its Postfix `/usr/sbin/sendmail`
  shim via the same invocation.
- `heinzel-email` now gives every outgoing message a human
  close. Between the body and the signature block Heinzel
  inserts a fixed two-line greeting:

      Viele Grüße
      Heinzel

  Heinzel is the author of the greeting; the operator
  attribution stays one block lower in the signature. A
  `Greeting:` line in `memory/user.md` (global) or
  `memory/servers/<host>/memory.md` (per-host) replaces the
  default wording verbatim, and a per-send instruction
  always wins over memory.
- `heinzel-email` now appends a fixed signature block to
  every outgoing message. The block uses the RFC 3676
  delimiter (`"-- "`) so MUAs like Gmail, Thunderbird and
  Apple Mail collapse it visually, and contains exactly
  three lines: "Sent by Heinzel on behalf of &lt;Operator
  name&gt;", and the project URL
  `https://github.com/wintermeyer/heinzel`.
- Operator name resolution follows a clear order: per-host
  `Operator name:` in `memory/servers/<host>/memory.md`,
  global `Operator name:` in `memory/user.md`, then Claude
  Code auto-memory (`user_profile.md` front-matter `name:`),
  `git config --global user.name`, GECOS full name, and
  finally `$USER`. First resolution via the derived sources
  is persisted to `memory/user.md` so future sessions are
  stable and the user can edit the canonical value.
- Per-server memory template extended with optional
  `Operator name:` and `Greeting:` overrides for hosts that
  should sign or close differently than the global default.
- `memory/user.md.example` grew commented
  `# Operator name: Your Full Name` and
  `# Greeting: <closing text>` hints so new installs
  discover both knobs during onboarding.
- Why: recipients of Heinzel emails had no indication that
  the message was sent automatically, no link to the
  project, and no record of which person asked Heinzel to
  send it — and the tail of the mail read abruptly.
  A two-line greeting plus a short signature covers all
  four without bloating the message.

## 2.4.2 — 2026-04-22

- Extend the MTA class in
  `rules/service-class-check.md` with three
  lightweight members that were missing from the
  v1 list: `msmtp-mta`, `nullmailer`, and `dma`
  (DragonFly Mail Agent). All three claim
  `/usr/sbin/sendmail` via Debian's alternatives
  system and play the same host-level role as
  postfix / exim4 / sendmail / opensmtpd. Without
  this, heinzel would silently install msmtp-mta
  next to an existing postfix.
- Probe updates per OS:
  - Debian/Ubuntu dpkg probe: add `msmtp-mta`,
    `nullmailer`, `dma`.
  - RHEL/Fedora/SUSE rpm probe: add `msmtp`
    (upstream RPM name, includes the sendmail
    shim) and `nullmailer`. `dma` is not commonly
    RPM-packaged, skipped.
  - FreeBSD pkg probe: add `msmtp*`, `nullmailer*`,
    `dma*`.
  - macOS brew probe: add `msmtp` to the members
    array.
- Option (c) ("run both side by side") remains
  available for the MTA class — two MTAs on
  different routes (e.g. postfix on port 25 plus
  msmtp-mta as an egress-only relay) is a
  legitimate configuration, unlike the time-sync
  and firewall classes.
- Why: found during 2.3.0 (heinzel-email) end-to-
  end validation on a fresh Debian 13 VM. The
  skill's 5R install path ran `apt-get install
  msmtp-mta bsd-mailx`, which 2.4.1's probe
  failed to catch because msmtp-mta wasn't a
  known class member. This release closes the
  loop.

## 2.4.1 — 2026-04-22

- Extend `rules/service-class-check.md` with four
  additional service classes:
  - **Time sync** — chrony, ntp (ntpd), openntpd,
    systemd-timesyncd
  - **DNS resolver** — unbound, bind9, dnsmasq,
    pdns-recursor, knot-resolver, systemd-resolved
  - **Firewall manager** — ufw, firewalld (frontends
    only; raw nftables/iptables are backends and not
    class members)
  - **Container runtime** — docker.io, docker-ce,
    moby-engine, podman, containerd.io
- Add a "systemd-provided members" subsection that
  distinguishes `systemd-timesyncd` and
  `systemd-resolved` from package-installed members.
  Those two ship inside systemd and are only a
  conflict when their unit is `is-active`, not just
  because the files exist.
- Flag option (c) ("run both side by side") as
  incoherent for two of the classes: time sync (only
  one daemon can own the clock) and firewall manager
  (two frontends stomp each other's rules and can
  cut off SSH). For those classes, present only
  options (a), (b), and (d).
- Add a FreeBSD note that `ntpd` and `local_unbound`
  ship in base rather than as packages, so the
  pkg-info probe has to be paired with a
  `service -e` check for them.
- Why: after 2.4.0 shipped with three classes
  (web/DB/MTA), these four cover the next tier where
  silent conflicts are common — systemd-timesyncd
  overridden by an installed chrony, docker.io
  pulled in on a podman host, ufw installed
  alongside firewalld, etc.

## 2.4.0 — 2026-04-22

- Add `rules/service-class-check.md`: a new mandatory
  pre-install guardrail that halts when a planned
  package install would add a second member of a
  service class already present on the host. v1 covers
  three classes: web servers (apache2, httpd, nginx,
  caddy, lighttpd), relational databases (postgresql,
  mariadb-server, mysql-server), and mail MTAs
  (postfix, exim4, sendmail, opensmtpd).
- Detection runs in two phases per OS (Debian/Ubuntu,
  RHEL/Fedora, SUSE, FreeBSD, macOS best-effort): an
  already-installed probe of the package DB, plus a
  package-manager dry-run (`apt-get --simulate`,
  `dnf --assumeno`, `zypper --dry-run`, `pkg -n`,
  `brew deps`) to catch *transitive* pulls before
  anything lands on disk.
- On conflict, heinzel stops and presents four
  options: keep the existing service and look for a
  compatible install variant; remove the existing
  service first (as a separate destructive action);
  run both side by side and hand off to
  `rules/port-check.md` for a non-default port or
  Unix socket; or abort. No silent "go ahead"
  overrides — the user must name the option.
- `CLAUDE.md` gets a short pointer section between
  "Port Conflict Check" and "CI/CD Deployment".
  The rule inherits the standard override chain via
  `memory/custom-rules/service-class-check.md` and
  `memory/servers/<hostname>/rules.md`, so users can
  add DNS resolvers, caches, or other classes
  without patching the base rule.
- Why: a user asked heinzel to install a package that
  transitively pulled in Apache on a host where
  Nginx was already serving. Heinzel proceeded
  anyway, leaving the host with two web servers
  fighting for ports 80/443. `rules/port-check.md`
  catches *runtime* collisions; this rule catches the
  *install-time* case that precedes them.

## 2.3.0 — 2026-04-22

- Add `.claude/skills/heinzel-email/`: a new on-demand
  skill to send ad-hoc text and file attachments by email
  about a managed server. The first email per host asks
  where to send from (local workstation vs the server
  itself) via a four-option picker; "always for this host"
  persists the choice into per-server `memory.md`. On the
  remote path, prefers an existing MTA (postfix, sendmail,
  msmtp, mail/mailx) and asks before installing one. Two
  further consent gates ("use existing MTA" and "install a
  new MTA") use the same once / always / never picker.
- Sends as a non-root user via `runuser`/`su -` whenever
  the SSH session is root, dropping to the username from
  `memory/user.md` after verifying the account exists and
  can invoke the chosen transport. The install step is the
  only root-privileged operation in the workflow.
- Attachments check the sender UID can read the file
  (offers skip / copy-via-root-to-readable-temp / send-as-
  root-with-WARN), gate on size (10 MB threshold, gzip
  offered for text logs), and show a `head -5` preview
  before sending. Cap of 5 attachments per message in v1.
- Falls back to a hand-built MIME multipart message piped
  to `msmtp -t` when only msmtp is available. macOS
  `/usr/bin/mail` doesn't support attachments and is
  refused cleanly with a `brew install mutt` suggestion
  rather than auto-installing on the workstation.
- Per-server config (recipient, source, transport, sender
  identity, policies) lives in
  `memory/servers/<host>/memory.md`, extending the existing
  `Mail:` / `Alert email:` lines convention already in use.
  No new memory subsystem.
- Why: heinzel reports lived only in the conversation;
  there was no way to ship a log snippet, a housekeeping
  summary, or a list of failed services to an inbox.
  Adding email keeps heinzel's "ask before installing,
  least privilege, prefer existing tooling" posture
  end-to-end.

## 2.2.0 — 2026-04-20

- Add `rules/service-reload.md`: service reload/restart
  policy. `systemctl reload` now auto-proceeds by
  default once the service's config test passes
  (`nginx -t`, `named-checkconf`, `apachectl configtest`,
  etc.). `systemctl restart` still asks, and the ask
  now uses a four-option picker (once / always / no /
  never) so answers can be remembered instead of asked
  again next time.
- Add `memory/service-policy.md` (optional, gitignored,
  with a committed `.example` template). Three lists:
  `reload-always-ask` (force reload to ask),
  `restart-auto` (let restart run silently),
  `restart-never` (refuse restart outright, no prompt).
  The four-option picker writes to the matching list
  so the policy grows by use, not by manual editing.
- Session Start Preflight now also quietly loads
  `memory/service-policy.md` so the policy is in
  context before the first reload/restart request.
- Update `rules/debian.md`, `rules/rhel.md`,
  `rules/suse.md`, `rules/freebsd.md`, `rules/macos.md`:
  cross-reference the new reload policy from their
  Service Manager sections.
- Why: `systemctl reload nginx` after an approved
  nginx config edit was always a tax — the user had
  already approved the real change, but had to approve
  the no-op reload on top of it. Treating reload as
  auto-proceed (with config-test guard) removes the
  noise; the policy file keeps the user in control of
  the services that are actually risky to reload, and
  of every restart.

## 2.1.1 — 2026-04-17

- Add `.github/workflows/tag-release.yml`: auto-creates and
  pushes the matching `vX.Y.Z` tag whenever a push to `main`
  changes `VERSION`. Idempotent — no-ops if the tag already
  exists.
- Why: tag creation was a manual step that was easy to forget
  (v2.1.0 shipped today without its tag until noticed). Users
  who pin via `bin/heinzel-update --pin` depend on tags
  existing, so missing tags are a real regression. Automating
  the step removes the failure mode entirely.
- This bump to 2.1.1 is also the first live test of the new
  workflow.

## 2.1.0 — 2026-04-17

- Migrate `rules/housekeeping.md` and `rules/security.md`
  to native Skills at `.claude/skills/heinzel-housekeeping/`
  and `.claude/skills/heinzel-security/`. Each skill has a
  lean `SKILL.md` (workflow + invocation rules) plus a
  `references/` subdirectory that splits baseline checks,
  OS-specific probes, service-specific probes, and report
  format into separately-loadable files.
- Why: `CLAUDE.md` and the prose "read `rules/X.md`"
  pattern load every rule into every session, even when
  the user only wants a quick `df -h`. Housekeeping
  (581 lines) and security (604 lines) are the two biggest
  rule files and are both on-demand workflows — textbook
  progressive-disclosure candidates. Moving them into
  skills means their descriptions (a few hundred
  characters) load at session start; the full bodies load
  only when the user asks for a housekeeping or security
  run. Roughly 1,100 lines of rules prose stops being
  always-loaded.
- Cross-tool compatibility: both Claude Code and OpenCode
  read `.claude/skills/*/SKILL.md` natively and use the
  same two-stage progressive disclosure (description at
  startup, full body on invoke). Heinzel's `CLAUDE.md`
  stays authoritative for both tools (OpenCode reads it
  as the fallback to `AGENTS.md`). If `OPENCODE_DISABLE_\
  CLAUDE_CODE=1` is set by the user, both `CLAUDE.md` and
  `.claude/skills/` go dark — that's a user opt-out, not
  a heinzel regression.
- Override chain preserved and normalized: each skill
  reads its own global override file whose name matches
  the skill — `memory/custom-rules/heinzel-\
  housekeeping.md` for the housekeeping skill and
  `memory/custom-rules/heinzel-security.md` for the
  security skill — followed by `memory/housekeeping.md`
  (free-form cross-server checks), the server's
  `memory.md`, and finally `memory/servers/<host>/\
  rules.md` (per-server `## Add:` / `## Replace:` /
  `## Remove:` overrides).
- Guardrails untouched: `first-connection.md`,
  `access-control.md`, `ssh-user.md`,
  `privilege-escalation.md`, `os-detection.md`,
  `activity-check.md`, `anomaly-detection.md` stay as
  always-loaded rule files. Skills have no always-load
  semantics, so mandatory preflight steps must not move.
- Deferred for a later release: `rules/version-check.md`
  (hybrid usage — proactive nudges during housekeeping
  plus on-demand checks — needs decoupling first) and
  path-scoped OS rules.

## 2.0.11 — 2026-04-14

- Fix SessionStart hook on Windows. The previous
  command `sh "$CLAUDE_PROJECT_DIR/.claude/hooks/check-updates.sh"`
  failed on Windows with `/usr/bin/sh: cannot
  execute binary file` because cmd.exe does not
  expand `$CLAUDE_PROJECT_DIR` and the quoted path
  was handed to `sh` as a broken argument.
- Hook now uses a relative path and `bash` instead
  of `sh` — Git for Windows ships `bash.exe`
  reliably, and Claude Code runs hooks with the
  project directory as the working directory.
- `check-updates.sh` only `cd`s into
  `$CLAUDE_PROJECT_DIR` when that variable is set
  and points to an existing directory, so the hook
  no longer exits silently if the variable is
  missing or mangled.

## 2.0.10 — 2026-04-14

- Fresh-install onboarding no longer asks the SSH
  user question twice. Previously, when a new user
  pointed heinzel at a specific server on the very
  first session, they got two near-identical
  pickers back-to-back: one for the default, one
  for the server. The two prompts looked
  duplicated and were confusing.
- `rules/ssh-user.md` now distinguishes three
  cases: (A) fresh install with a server already
  specified — one combined question whose answer
  is saved as both the default and the per-server
  entry; (B) fresh install with no target — ask
  only for the default; (C) default exists, first
  connection to a new server — per-server prompt
  as before.
- The combined question makes the dual save
  explicit in the prompt text so the user
  understands one answer covers both.

## 2.0.9 — 2026-04-14

- First-time SSH-user interview now uses the
  `AskUserQuestion` picker in Claude Code (real
  selectable options, the "checkbox UI"), falling
  back to the ASCII `[1/2/3]` prompt in OpenCode
  and other tools that lack the picker. Same for
  the per-server first-connection prompt.
- CLAUDE.md's Session Start Preflight section now
  explicitly forbids improvising setup questions
  or bundling multiple questions into one prompt
  — Claude must hand off to `rules/ssh-user.md`'s
  interview format verbatim.

Why: on a fresh install the first interaction
was a freeform numbered list ("1. SSH username
to use… 2. Where should I save it?") instead of
the prescribed three-option picker. New users
lost the nicest part of the onboarding flow.

## 2.0.8 — 2026-04-14

- New "Session Start Preflight" section in
  CLAUDE.md tells Claude to load the initial memory
  files (`user.md`, `blacklist.md`, `readonly.md`,
  `custom-rules/all.md`) via the Read tool instead
  of a shell `for`-loop with `cat`, and to
  announce the preflight in one friendly line
  first. Fresh-install users previously saw a
  cryptic Bash permission prompt before anything
  else happened; now they see a short human
  sentence and no prompt at all in the common
  case.

## 2.0.7 — 2026-04-14

- CLAUDE.md now tells the workstation AI not to
  read `CHANGELOG.md` unless the user asks. Release
  notes are mostly for heinzel developers, not for
  sysadmin sessions; `git log` is the source of
  truth for repo history.

## 2.0.6 — 2026-04-14

Three bug fixes found during an audit of the shell
scripts:

- `bin/heinzel-backup --help` failed with "awk:
  can't open file" when invoked with a path that
  didn't resolve from the repo root (e.g.
  `sh ./heinzel-backup --help` from inside `bin/`).
  The script `cd`s to the repo root before
  `usage()` runs, so the relative `$0` was broken.
  Now computes an absolute path to self and passes
  that to `awk`.
- `.claude/hooks/check-updates.sh` could hang on
  `git pull` if the remote required credentials
  (HTTPS with expired token). The SessionStart
  hook's 15s timeout would kill it mid-operation.
  Now sets `GIT_TERMINAL_PROMPT=0` and a no-op
  `GIT_ASKPASS` so git fails fast instead.
- `bin/heinzel-update --pin <tag>` rejected valid
  remote tags on fresh or shallow clones because
  `git rev-parse` only looks at local refs. Now
  runs `git fetch --tags --quiet` first so
  remote-only tags resolve.

## 2.0.5 — 2026-04-14

- Native Windows (Git Bash) now works as a
  workstation. The SessionStart hook is invoked via
  `sh …` explicitly instead of relying on the file
  exec bit, `bin/heinzel-migrate` is called the
  same way, and a new `.gitattributes` forces LF
  line endings on all shell scripts so
  `core.autocrlf=true` on Windows can't corrupt the
  shebang.
- README Prerequisites spells out the Windows
  options: WSL (recommended) or Git for Windows
  (Git Bash). PowerShell and `cmd.exe` are
  explicitly unsupported as the launch shell.

Why: the previous README claimed Windows support
"natively or via WSL," but the auto-update hook
and helper scripts weren't actually portable to a
non-WSL Windows environment. These changes close
the gap for Git Bash users without adding
PowerShell duplicates.

## 2.0.4 — 2026-04-14

- README clarifies that Heinzel manages Linux,
  FreeBSD, and macOS *targets* but runs on any
  workstation where the AI tool runs — including
  Windows (via WSL or natively).

Why: users have asked whether they need a
Linux/macOS workstation to use Heinzel. They don't
— the repo is plain files and shell scripts, and
the only platform constraints are on the managed
targets, not the workstation.

## 2.0.3 — 2026-04-14

- `rules/ssh-user.md` now specifies a three-option
  interview for the SSH-user prompt: the current OS
  user (detected via `whoami`/`$USER`), `root`, or
  a custom name. Applies to both the initial
  default setup (when `memory/user.md` is missing)
  and to first-connection-to-a-new-server prompts.

Why: on a fresh install, heinzel already knows who
launched it — asking "what's your typical
username?" as an open question was clumsy. Offering
the detected OS user as the preselected default,
with `root` and "other…" one keystroke away, gets
most installs through setup in a single `1` press.

## 2.0.2 — 2026-04-14

- New `rules/first-connection.md` consolidates the
  mandatory onboarding pipeline (blacklist,
  read-only, DNS alias, SSH user, OS detection,
  server memory, activity check) into one ordered
  checklist. The sequence was previously spread
  across six rule files with no single entry point.
- `CLAUDE.md` gains a **No Shortcuts for "Quick"
  Questions** section and a direct pointer to the
  new checklist from the Remote mode section.

Why: on a managed host, Claude ran `df -h` in
response to a disk-space question and skipped
the entire onboarding pipeline, citing "you only
asked a quick question." No rule permitted that
shortcut — Claude invented it. Tightening the
language and providing a single ordered checklist
removes the reasoning gap.

## 2.0.1 — 2026-04-14

- `bin/heinzel-backup` now uses `mktemp
  "${TMPDIR:-/tmp}/heinzel-backup.XXXXXX"` instead
  of `mktemp -t`, which differs between BSD (macOS)
  and GNU (Linux) — the old form worked by
  accident on macOS but produced an awkward file
  name on Linux
- README Project Structure tree now lists
  `rules/activity-check.md` and
  `rules/best-practices.md`, which were inventoried
  missing during the 2.0 audit

## 2.0.0 — 2026-04-14

**BREAKING:** All user state is now consolidated
under `memory/`. Backups are a single
`tar czf backup.tgz memory/` — no more tracking
three scattered locations.

- `rules/custom/` → `memory/custom-rules/`
- `opencode.json` → `memory/opencode.json`
- `opencode.json.example` → `memory/opencode.json.example`
- `.gitignore` rewritten around the new single
  user-state root with team-mode opt-in comments
- New `bin/heinzel-backup` script: dry-run, backup,
  and restore a `memory/` archive. Restore
  validates entries live under `memory/` and
  refuses to overwrite existing state without
  `--force`
- Auto-migration: `.claude/hooks/check-updates.sh`
  now detects the 1.x layout on session start and
  moves files into place, idempotently
- README gained a "Backup & Restore" section and a
  "Upgrading from 1.x to 2.0.0" walkthrough

Why: previously, user state was spread across
`memory/*`, `rules/custom/`, and the repo-root
`opencode.json`, which made backups a scripted
operation rather than a one-liner and required
multiple `.gitignore` blocks that had drifted
apart. Pulling everything under `memory/` makes the
mental model, the gitignore, and the backup story
all collapse to one directory.

Users on pinned 1.x tags won't be affected until
they unpin; everyone on `main` gets auto-migrated
on the next Claude Code session start. OpenCode
users or anyone bypassing the hook should run
`bin/heinzel-update` (or follow the manual steps
in the README's upgrade section).

## 1.0.6 — 2026-04-14

- Reframed the "Risks & Responsibilities" section:
  Heinzel is now positioned as a help for everybody
  — newcomers and veterans alike — rather than a
  tool only for experienced sysadmins, while being
  honest that no guarantee is possible

## 1.0.5 — 2026-04-14

- Merged the duplicate "Getting Started" section
  into "How to Install": Prerequisites and Team
  setup are now subsections of install, removing
  two parallel install guides
- Renamed the Features entry "Auto-detection" to
  "Auto OS-detection" and dropped its example
  prompt snippets

## 1.0.4 — 2026-04-14

- README install guide now mentions that Heinzel
  asks a few questions on the first connection
  (e.g. which SSH user) and remembers the answers

## 1.0.3 — 2026-04-14

- README restructured: renamed "How It Works" to
  "How to Install", promoted feature showcases into
  a dedicated "Features" section, moved
  "Updates & Versioning" directly after install, and
  replaced generic "the AI" phrasing with "Heinzel"
  for a consistent voice
- Clarified in the README that auto-update is
  skipped when pinned to a tag, on a non-`main`
  branch, or when `HEINZEL_NO_UPDATE=1`

## 1.0.2 — 2026-04-14

- Changelog rule now records the *why* of an action
  (inline `— because <reason>` or separate `Reason:`
  entry) when the motivation is known

## 1.0.0 — 2026-04-13

- Initial versioned release
- Auto-update hook with version awareness
- Version pinning support via git tags
- Standalone update script for OpenCode users
