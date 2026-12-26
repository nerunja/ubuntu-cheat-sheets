# Geek Techniques Cheat Sheet

Lesser-known but very handy Linux / SSH / Git / Docker / nginx tricks, collected one at a time.
New techniques are appended at the end.

---

## Index

| # | Area | Technique |
|---|---|---|
| 1 | files | [rsync between two local folders](#1-rsync-between-two-local-folders) |
| 2 | git | [Git remote pointing at a folder or network path](#2-git-remote-pointing-at-a-folder-or-network-path) |
| 3 | nginx | [HTTPS and SSH on the same port 443 (stream + ssl_preread)](#3-https-and-ssh-on-the-same-port-443-stream--ssl_preread) |
| 4 | ssh | [SSH connection multiplexing](#4-ssh-connection-multiplexing) |
| 5 | shell | [Process substitution](#5-process-substitution) |
| 6 | git | [git worktree](#6-git-worktree) |
| 7 | docker | [nsenter into a container's network namespace](#7-nsenter-into-a-containers-network-namespace) |
| 8 | debugging | [Deleted-but-open files eating disk (lsof +L1)](#8-deleted-but-open-files-eating-disk-lsof-l1) |
| 9 | networking | [curl --resolve / --connect-to](#9-curl---resolve----connect-to) |
| 10 | nginx | [mirror: shadow live traffic to a new backend](#10-nginx-mirror-shadow-live-traffic-to-a-new-backend) |
| 11 | ssh | [SSH escape sequences](#11-ssh-escape-sequences) |
| 12 | git | [git bisect run](#12-git-bisect-run) |
| 13 | linux | [systemd-run: cap any command's memory/CPU](#13-systemd-run-cap-any-commands-memorycpu) |
| 14 | shell | [Edit the command in $EDITOR (Ctrl-X Ctrl-E, fc)](#14-edit-the-command-in-editor-ctrl-x-ctrl-e-fc) |
| 15 | networking | [socat: instant port forwarder / bridge](#15-socat-instant-port-forwarder--bridge) |
| 16 | docker | [docker diff](#16-docker-diff) |
| 17 | debugging | [strace a running process](#17-strace-a-running-process) |
| 18 | nginx | [nginx -T: dump the full merged config](#18-nginx--t-dump-the-full-merged-config) |
| 19 | ssh | [ProxyJump through a bastion](#19-proxyjump-through-a-bastion) |
| 20 | git | [git reflog: recover lost commits](#20-git-reflog-recover-lost-commits) |
| 21 | linux | [/proc/PID introspection + prlimit](#21-procpid-introspection--prlimit) |
| 22 | docker | [BuildKit cache mounts](#22-buildkit-cache-mounts) |
| 23 | shell | [xargs -P / -0 for safe parallel jobs](#23-xargs--p---0-for-safe-parallel-jobs) |
| 24 | debugging | [Where is a hung process stuck? (gdb, /proc stack, py-spy)](#24-where-is-a-hung-process-stuck) |
| 25 | networking | [ss filters and per-connection TCP stats](#25-ss-filters-and-per-connection-tcp-stats) |
| 26 | nginx | [Serve stale content when the backend is down](#26-serve-stale-content-when-the-backend-is-down) |
| 27 | git | [Pickaxe search and line history](#27-pickaxe-search-and-line-history) |
| 28 | ssh | [Reverse tunnel to a box behind NAT](#28-reverse-tunnel-to-a-box-behind-nat) |
| 29 | linux | [inotifywait: react to file changes](#29-inotifywait-react-to-file-changes) |
| 30 | docker | [The PID 1 signal problem](#30-the-pid-1-signal-problem) |
| 31 | shell | [Brace expansion + history shortcuts](#31-brace-expansion--history-shortcuts) |
| 32 | networking | [Debug TLS with openssl s_client](#32-debug-tls-with-openssl-s_client) |
| 33 | nginx | [Rate limiting with limit_req](#33-rate-limiting-with-limit_req) |
| 34 | debugging | [Find what crashed a server with journalctl](#34-find-what-crashed-a-server-with-journalctl) |
| 35 | git | [Fix an older commit with --fixup + --autosquash](#35-fix-an-older-commit-with---fixup----autosquash) |
| 36 | docker | [Compose healthcheck + depends_on: service_healthy](#36-compose-healthcheck--depends_on-service_healthy) |
| 37 | linux | [chattr +i / +a: immutable and append-only files](#37-chattr-i--a-immutable-and-append-only-files) |
| 38 | ssh | [ssh -D: dynamic SOCKS proxy](#38-ssh--d-dynamic-socks-proxy) |
| 39 | shell | [Bash strict mode + trap](#39-bash-strict-mode--trap) |
| 40 | networking | [Live remote packet capture into local Wireshark](#40-live-remote-packet-capture-into-local-wireshark) |
| 41 | nginx | [nginx auth_request: one login check in front of any app](#41-nginx-auth_request-one-login-check-in-front-of-any-app) |
| 42 | debugging | [eBPF one-shot tools (bcc / bpftrace)](#42-ebpf-one-shot-tools-bcc--bpftrace) |
| 43 | git | [git rerere: reuse recorded conflict resolutions](#43-git-rerere-reuse-recorded-conflict-resolutions) |
| 44 | docker | [docker context / DOCKER_HOST=ssh://](#44-docker-context--docker_hostssh) |
| 45 | linux | [systemd timers: a better cron](#45-systemd-timers-a-better-cron) |
| 46 | ssh | [authorized_keys forced commands + rrsync](#46-authorized_keys-forced-commands--rrsync) |
| 47 | shell | [jq power moves](#47-jq-power-moves) |
| 48 | networking | [dig power moves](#48-dig-power-moves) |
| 49 | nginx | [nginx split_clients: sticky percentage canaries](#49-nginx-split_clients-sticky-percentage-canaries) |
| 50 | debugging | [perf + flame graphs: where does CPU go?](#50-perf--flame-graphs-where-does-cpu-go) |
| 51 | git | [Partial clone + sparse-checkout for huge repos](#51-partial-clone--sparse-checkout-for-huge-repos) |
| 52 | docker | [Ship images without a registry](#52-ship-images-without-a-registry) |
| 53 | linux | [OOM killer control](#53-oom-killer-control) |
| 54 | shell | [Keep a running job alive after logout (disown, reptyr)](#54-keep-a-running-job-alive-after-logout-disown-reptyr) |
| 55 | networking | [Measure throughput and test ports (iperf3, nc)](#55-measure-throughput-and-test-ports-iperf3-nc) |
| 56 | nginx | [Drop scanners and unknown hosts in nginx (return 444)](#56-drop-scanners-and-unknown-hosts-in-nginx-return-444) |
| 57 | git | [Per-folder git identity with includeIf](#57-per-folder-git-identity-with-includeif) |
| 58 | docker | [Debug shell-less containers with a sidecar](#58-debug-shell-less-containers-with-a-sidecar) |
| 59 | ssh | [Mount a remote folder over SSH (sshfs)](#59-mount-a-remote-folder-over-ssh-sshfs) |
| 60 | linux | [Find what holds a disk or port (fuser)](#60-find-what-holds-a-disk-or-port-fuser) |
| 61 | debugging | [Request timing breakdown with curl -w](#61-request-timing-breakdown-with-curl--w) |
| 62 | git | [git stash beyond the basics](#62-git-stash-beyond-the-basics) |
| 63 | nginx | [Bulk redirects with a map file](#63-bulk-redirects-with-a-map-file) |
| 64 | docker | [Reclaim Docker disk safely](#64-reclaim-docker-disk-safely) |
| 65 | shell | [Set operations on lists (comm)](#65-set-operations-on-lists-comm) |
| 66 | ssh | [Taming known_hosts](#66-taming-known_hosts) |
| 67 | networking | [Ask the kernel which route a packet takes](#67-ask-the-kernel-which-route-a-packet-takes) |
| 68 | linux | [systemd drop-in overrides](#68-systemd-drop-in-overrides) |
| 69 | debugging | [Inspect crashes after the fact (coredumpctl)](#69-inspect-crashes-after-the-fact-coredumpctl) |
| 70 | git | [A whole repo in one file (git bundle)](#70-a-whole-repo-in-one-file-git-bundle) |
| 71 | shell | [Prevent overlapping runs (flock)](#71-prevent-overlapping-runs-flock) |
| 72 | nginx | [App authorizes, nginx sends the file (X-Accel-Redirect)](#72-app-authorizes-nginx-sends-the-file-x-accel-redirect) |
| 73 | docker | [Files out of a Docker build (--output)](#73-files-out-of-a-docker-build---output) |

---

## 1. rsync between two local folders

rsync is not just for remote copies. Locally it gives you resumable, incremental, verifiable copies.

```bash
rsync -aHAX --info=progress2 /src/ /dst/      # trailing slash on src = copy contents
rsync -a --delete /src/ /dst/                 # exact mirror (removes extras in dst)
rsync -an --delete /src/ /dst/                # dry run first (-n)
```

---

## 2. Git remote pointing at a folder or network path

A remote does not need a server. Any path to a bare repo works.

```bash
git init --bare /mnt/nas/repos/project.git
git remote add nas /mnt/nas/repos/project.git   # or file:///mnt/nas/repos/project.git
git push nas main
git clone /mnt/nas/repos/project.git
```

---

## 3. HTTPS and SSH on the same port 443 (stream + ssl_preread)

nginx `stream` peeks at the TLS ClientHello; SSH has none, so it falls to the default.

```nginx
stream {
    map $ssl_preread_protocol $upstream {
        ""      127.0.0.1:22;     # not TLS -> SSH
        default 127.0.0.1:8443;   # TLS -> https server
    }
    server {
        listen 443;
        proxy_pass $upstream;
        ssl_preread on;
    }
}
```

Move your `http { server { listen 443 ssl; } }` to `listen 8443 ssl;`.

---

## 4. SSH connection multiplexing

Reuse one TCP+auth connection for every later ssh/scp/rsync/git to the same host. Near-instant logins.

```sshconfig
# ~/.ssh/config
Host *
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
```

```bash
ssh -O check host    # is a master running?
ssh -O exit host     # close it
```

---

## 5. Process substitution

`<(cmd)` turns a command's output into a file path.

```bash
diff <(sort a.txt) <(sort b.txt)
diff <(ssh web1 cat /etc/nginx/nginx.conf) <(ssh web2 cat /etc/nginx/nginx.conf)
comm -13 <(sort old.lst) <(sort new.lst)      # lines only in new
```

---

## 6. git worktree

Check out several branches side by side from one repo, no stash, no second clone.

```bash
git worktree add ../proj-hotfix hotfix/1.2
git worktree add -b feature/x ../proj-x main
git worktree list
git worktree remove ../proj-hotfix
```

---

## 7. nsenter into a container's network namespace

Use host tools (tcpdump, ss, curl) inside a container that has none.

```bash
PID=$(docker inspect -f '{{.State.Pid}}' mycontainer)
sudo nsenter -t "$PID" -n ss -tlnp
sudo nsenter -t "$PID" -n tcpdump -i eth0 port 80
```

---

## 8. Deleted-but-open files eating disk (lsof +L1)

`df` says full, `du` says not. A process still holds a deleted file.

```bash
sudo lsof +L1                         # open files with link count 0
sudo lsof +L1 | grep -i log
: > /proc/<PID>/fd/<FD>               # truncate it without restarting the process
```

---

## 9. curl --resolve / --connect-to

Test a site on a specific server before (or without) changing DNS, with correct SNI and Host.

```bash
curl -v --resolve example.com:443:203.0.113.10 https://example.com/
curl -v --connect-to example.com:443:new-lb.internal:443 https://example.com/
```

---

## 10. nginx mirror: shadow live traffic to a new backend

Copy every request to a second backend; its responses are ignored.

```nginx
location / {
    mirror /mirror;
    mirror_request_body on;
    proxy_pass http://old_backend;
}
location = /mirror {
    internal;
    proxy_pass http://new_backend$request_uri;
}
```

---

## 11. SSH escape sequences

Type at the start of a line (press Enter first).

```text
~.    kill a hung session
~C    open ssh> prompt: -L 8080:localhost:80 adds a forward live
~#    list forwarded connections
~?    help
~~    send a literal ~ (nested ssh)
```

---

## 12. git bisect run

Let git binary-search the breaking commit automatically. Script exit 0 = good, 1-127 = bad, 125 = skip.

```bash
git bisect start HEAD v1.4.0
git bisect run ./test.sh            # or: git bisect run make test
git bisect reset
```

---

## 13. systemd-run: cap any command's memory/CPU

Run an ad-hoc command in its own cgroup with limits.

```bash
sudo systemd-run --scope -p MemoryMax=1G -p CPUQuota=50% ./heavy-job.sh
systemd-run --user --scope -p MemoryMax=500M make -j8
```

---

## 14. Edit the command in $EDITOR (Ctrl-X Ctrl-E, fc)

```text
Ctrl-X Ctrl-E   open the current command line in $EDITOR, runs on save
fc              open the previous command in $EDITOR
fc -l -10       list the last 10 commands
```

---

## 15. socat: instant port forwarder / bridge

```bash
socat TCP-LISTEN:8080,fork,reuseaddr TCP:10.0.0.5:80          # port forward
socat TCP-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock   # TCP -> unix socket
socat - UNIX-CONNECT:/run/some.sock                            # talk to a socket by hand
```

---

## 16. docker diff

See which files a container changed compared to its image. `A` added, `C` changed, `D` deleted.

```bash
docker diff mycontainer
```

---

## 17. strace a running process

See what a live process is opening or connecting to.

```bash
sudo strace -f -e trace=openat,connect -p <PID>
sudo strace -f -e trace=network -s 200 -p <PID>
sudo strace -c -p <PID>                       # syscall summary, Ctrl-C to print
```

---

## 18. nginx -T: dump the full merged config

Tests the config and prints every file with all `include`s expanded.

```bash
sudo nginx -T
sudo nginx -T | grep -n server_name
```

---

## 19. ProxyJump through a bastion

```bash
ssh -J user@bastion user@10.0.0.12
scp -J bastion file.txt 10.0.0.12:/tmp/
```

```sshconfig
Host private-*
    ProxyJump bastion
```

Works transparently for scp, rsync and git once in `~/.ssh/config`.

---

## 20. git reflog: recover lost commits

Every HEAD move is logged locally, so "lost" commits after a bad reset/rebase/branch delete are still there.

```bash
git reflog
git reset --hard HEAD@{2}
git branch rescued <sha>
```

---

## 21. /proc/PID introspection + prlimit

```bash
tr '\0' '\n' < /proc/<PID>/environ     # its environment
ls -l /proc/<PID>/cwd /proc/<PID>/exe  # working dir and binary
cat /proc/<PID>/limits                 # ulimits it actually got
grep -E 'VmRSS|Threads' /proc/<PID>/status
sudo prlimit --pid <PID> --nofile=65535:65535   # raise limits on a running process
```

---

## 22. BuildKit cache mounts

Keep package caches across Docker builds without bloating the image.

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    apt-get update && apt-get install -y build-essential
```

---

## 23. xargs -P / -0 for safe parallel jobs

```bash
find . -name '*.png' -print0 | xargs -0 -P "$(nproc)" -n 1 optipng
cat hosts.txt | xargs -P 10 -I{} ssh {} uptime
```

`-print0`/`-0` survives spaces and newlines in filenames.

---

## 24. Where is a hung process stuck?

```bash
sudo gdb -p <PID> -batch -ex 'thread apply all bt'   # native stack of every thread
sudo cat /proc/<PID>/stack                           # kernel-side stack
cat /proc/<PID>/wchan; echo                          # kernel function it's waiting in
sudo py-spy dump --pid <PID>                         # Python stack
```

---

## 25. ss filters and per-connection TCP stats

```bash
ss -tn state established '( dport = :443 or sport = :443 )'
ss -tn state time-wait | wc -l
ss -tlnp                                  # listening sockets with process
ss -ti dst 10.0.0.5                       # rtt, retrans, cwnd per connection
```

---

## 26. Serve stale content when the backend is down

```nginx
proxy_cache_path /var/cache/nginx keys_zone=app:10m max_size=1g inactive=1d;

location / {
    proxy_cache app;
    proxy_cache_valid 200 1s;                       # microcaching
    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    proxy_cache_background_update on;
    proxy_cache_lock on;                            # one request refreshes, rest wait
    proxy_pass http://backend;
}
```

---

## 27. Pickaxe search and line history

```bash
git log -S 'MAX_RETRIES' --oneline        # commits where the count of this string changed
git log -G 'timeout\s*=' -p               # commits whose diff matches a regex
git log -L 40,60:src/app.py               # history of a line range
git log -L :parse_config:src/config.py    # history of a function
```

---

## 28. Reverse tunnel to a box behind NAT

From the NATed box, expose its SSH on a public server.

```bash
ssh -N -R 2222:localhost:22 user@public-server
# then on public-server:
ssh -p 2222 user@localhost
```

Keep it up with autossh:

```bash
autossh -M 0 -N -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 2222:localhost:22 user@public-server
```

(Wrap it in a systemd service with `Restart=always` for reboots.)

---

## 29. inotifywait: react to file changes

```bash
inotifywait -m -e close_write,moved_to --format '%w%f' /srv/conf |
  while read -r f; do echo "changed: $f"; systemctl reload nginx; done

# raise limits if you watch many files
sudo sysctl fs.inotify.max_user_watches=524288
```

---

## 30. The PID 1 signal problem

PID 1 in a container ignores signals it has no handler for, so `docker stop` waits 10s then kills.

```bash
docker run --init myimage            # tiny init (tini) as PID 1, forwards signals, reaps zombies
```

```dockerfile
CMD ["node", "server.js"]            # exec form, not: CMD node server.js
```

```bash
# in entrypoint.sh, end with exec so your app becomes PID 1
exec "$@"
```

---

## 31. Brace expansion + history shortcuts

```bash
cp nginx.conf{,.bak}            # cp nginx.conf nginx.conf.bak
mkdir -p app/{src,tests,docs}
mv file.{txt,md}

!!            # last command (sudo !!)
!$            # last argument of the previous command
^old^new      # rerun last command replacing first "old"
!!:gs/a/b/    # rerun last command replacing all "a" with "b"
```

---

## 32. Debug TLS with openssl s_client

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer
openssl s_client -connect example.com:443 -tls1_2      # does it still accept TLS 1.2?
```

---

## 33. Rate limiting with limit_req

```nginx
http {
    geo $limited { default 1; 10.0.0.0/8 0; 192.168.1.10 0; }
    map $limited $limit_key { 0 ""; 1 $binary_remote_addr; }   # empty key = not limited
    limit_req_zone $limit_key zone=api:10m rate=10r/s;

    server {
        location /api/ {
            limit_req zone=api burst=20 nodelay;
            limit_req_status 429;
            proxy_pass http://backend;
        }
    }
}
```

---

## 34. Find what crashed a server with journalctl

```bash
journalctl --list-boots                       # every boot the journal knows about
journalctl -b -1 -p err -n 50                 # last 50 errors from the previous boot
journalctl -b -1 -e                           # jump to the end of the previous boot (what happened just before)
journalctl -k -b -1 | grep -i -E 'oom|panic|i/o error'   # kernel: OOM kills, panics, disk errors
journalctl -b -1 --grep 'killed process'      # built-in regex filter
journalctl -u nginx --since '1 hour ago' -o cat   # message text only, no prefixes
journalctl _COMM=java -b -1                   # by process name (or _PID=1234)
```

If `--list-boots` only shows the current boot, the journal is in RAM only. Make it persistent:

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

---

## 35. Fix an older commit with --fixup + --autosquash

Spotted a bug in a commit three commits back? Commit the fix marked as a fixup, and let rebase fold it in automatically. No manual reordering in the interactive editor.

```bash
git add -p
git commit --fixup=<sha>                  # creates "fixup! <original subject>"
git rebase -i --autosquash <sha>~1        # fixup is already moved and marked; just save
```

Extras:

```bash
git commit --fixup=:/'parse config'       # find the target commit by message instead of sha
git config --global rebase.autoSquash true   # plain "git rebase -i" then autosquashes
git commit --fixup=amend:<sha>            # also replace the target's commit message
git commit --fixup=reword:<sha>           # change only the message, no code
```

Only for commits you have not pushed (or on your own branch): it rewrites history.

---

## 36. Compose healthcheck + depends_on: service_healthy

`depends_on` alone only waits for the container to *start*, not to be *ready*. Add a healthcheck and wait on it.

```yaml
services:
  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy     # also: service_started, service_completed_successfully
```

```bash
docker compose ps                                  # shows (healthy) / (unhealthy)
docker inspect --format '{{json .State.Health}}' <container> | jq
```

---

## 37. chattr +i / +a: immutable and append-only files

File attributes that even root can't bypass without removing them first.

```bash
sudo chattr +i /etc/resolv.conf        # immutable: no edit, delete, rename, or link
sudo chattr +a /var/log/audit.log      # append-only: >> works, > and rm fail
lsattr /etc/resolv.conf                # ----i---------e------- /etc/resolv.conf
sudo chattr -i /etc/resolv.conf        # remove it again
```

> Classic use: stop NetworkManager/DHCP from overwriting `/etc/resolv.conf`. If `rm` says "Operation not permitted" as root, check `lsattr`.

---

## 38. ssh -D: dynamic SOCKS proxy

Turn any SSH server into a SOCKS5 proxy into its network.

```bash
ssh -N -D 1080 user@jumphost
curl --socks5-hostname localhost:1080 http://intranet.local/   # DNS resolved remotely too
```

Browser: set SOCKS5 proxy `localhost:1080` (and "proxy DNS when using SOCKS v5").

```sshconfig
Host work-proxy
    HostName jumphost
    DynamicForward 1080
```

---

## 39. Bash strict mode + trap

```bash
#!/usr/bin/env bash
set -Eeuo pipefail          # exit on error, unset vars, failed pipes; -E passes ERR trap into functions

tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT                                           # always clean up
trap 'echo "error on line $LINENO: $BASH_COMMAND" >&2' ERR          # say where it died
```

> Allow an expected failure explicitly: `grep foo file || true`.

---

## 40. Live remote packet capture into local Wireshark

Capture on a server, watch live in Wireshark on your laptop, no pcap file copying.

```bash
ssh user@server 'sudo tcpdump -i eth0 -U -s0 -w - not port 22' | wireshark -k -i -
```

`-U` flushes each packet, `-w -` writes pcap to stdout, `not port 22` skips your own SSH traffic. Needs passwordless sudo for tcpdump (or capabilities on it).

---

## 41. nginx auth_request: one login check in front of any app

nginx sends a subrequest to an auth service; 2xx lets the request through, 401/403 blocks it.

```nginx
location / {
    auth_request /_auth;
    auth_request_set $user $upstream_http_x_user;
    proxy_set_header X-User $user;
    proxy_pass http://app;
}

location = /_auth {
    internal;
    proxy_pass http://auth-service/verify;
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    proxy_set_header X-Original-URI $request_uri;
}

error_page 401 = @login;
location @login { return 302 /login?rd=$request_uri; }
```

> This is how oauth2-proxy / Authelia sit in front of apps that have no login of their own.

---

## 42. eBPF one-shot tools (bcc / bpftrace)

See system-wide activity live with near-zero overhead.

```bash
sudo apt install bpfcc-tools bpftrace     # tools are named *-bpfcc on Ubuntu

sudo execsnoop-bpfcc            # every new process, with args (catches short-lived ones)
sudo opensnoop-bpfcc -p <PID>   # files being opened
sudo tcpconnect-bpfcc           # outbound TCP connections, by process
sudo biolatency-bpfcc           # disk I/O latency histogram

sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
```

---

## 43. git rerere: reuse recorded conflict resolutions

"Reuse recorded resolution". Resolve a conflict once; git replays your fix the next time the same conflict appears (repeated rebases, long-lived branches).

```bash
git config --global rerere.enabled true
git config --global rerere.autoupdate true   # also stage the reused resolution
git rerere status        # files rerere is tracking right now
git rerere diff          # what it would apply
git rerere forget path/to/file   # drop a bad recorded resolution
```

---

## 44. docker context / DOCKER_HOST=ssh://

Drive a remote Docker host from your laptop over SSH. No exposed TCP port, no TLS certificates.

```bash
DOCKER_HOST=ssh://user@vps docker ps                 # one-off

docker context create vps --docker "host=ssh://user@vps"
docker context use vps                               # every docker / compose command now hits the VPS
docker --context vps compose up -d
docker context use default
```

> Combine with SSH multiplexing (#4) so each command doesn't pay the SSH handshake.

---

## 45. systemd timers: a better cron

Logged runs, catch-up after downtime, randomized start, resource limits.

```bash
sudo systemd-run --on-calendar='*-*-* 03:00' /usr/local/bin/backup.sh   # ad-hoc timer, no files
systemctl list-timers --all                                            # next/last run of every timer
systemd-analyze calendar 'Mon..Fri 09:00'                              # check a schedule expression
```

```ini
# /etc/systemd/system/backup.timer   (pairs with backup.service)
[Timer]
OnCalendar=daily
Persistent=true            # run on boot if a run was missed while powered off
RandomizedDelaySec=15m

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl enable --now backup.timer
journalctl -u backup.service         # output of every run
```

---

## 46. authorized_keys forced commands + rrsync

Lock an automation key down to exactly one job.

```text
# ~/.ssh/authorized_keys
command="/usr/local/bin/do-backup",restrict,from="203.0.113.0/24" ssh-ed25519 AAAA... backup-bot
command="rrsync -ro /srv/backups",restrict ssh-ed25519 AAAA... pull-only
```

- `command=` runs that, whatever the client asked for (original request is in `$SSH_ORIGINAL_COMMAND`)
- `restrict` disables port/agent/X11 forwarding and PTY
- `from=` limits source IPs
- `rrsync` (ships with rsync) confines rsync to one directory; `-ro` read-only, `-wo` write-only

---

## 47. jq power moves

```bash
jq '.items[] | select(.status == "failed") | .name' data.json
jq -r '.users[] | [.id, .name, .email] | @tsv' users.json        # tab-separated, pipe into column -t
jq 'group_by(.region) | map({region: .[0].region, count: length})' hosts.json
jq --arg h "$HOST" '.[] | select(.host == $h)' hosts.json        # pass shell vars safely
jq '.version = "2.0"' package.json | sponge package.json         # in-place edit (sponge: moreutils)
```

---

## 48. dig power moves

```bash
dig +short example.com A
dig +trace example.com                    # walk root -> TLD -> authoritative
dig NS example.com +short                 # who is authoritative?
dig @ns1.provider.com example.com A       # ask the authoritative server directly (bypasses caches)
dig example.com A +noall +answer          # just the answer, with remaining TTL
dig -x 203.0.113.10 +short                # reverse lookup
```

> DNS migration: lower TTL days ahead, check old and new authoritative servers with `@`, then watch the TTL count down on public resolvers (`dig @1.1.1.1`, `dig @8.8.8.8`).

---

## 49. nginx split_clients: sticky percentage canaries

```nginx
split_clients "${remote_addr}${http_user_agent}" $variant {
    10%  canary;
    *    stable;
}

map $cookie_canary $backend {
    "1"     canary;          # force canary with cookie canary=1
    default $variant;
}

upstream stable { server 10.0.0.10:8080; }
upstream canary { server 10.0.0.20:8080; }

server {
    location / { proxy_pass http://$backend; }
}
```

Same client always lands on the same side (hash of the key), and you bump 10% -> 50% -> 100% with a reload.

---

## 50. perf + flame graphs: where does CPU go?

```bash
sudo perf top                               # live hottest functions system-wide
sudo perf top -p <PID>
sudo perf record -F 99 -g -p <PID> -- sleep 30
sudo perf report

# flame graph (git clone https://github.com/brendangregg/FlameGraph)
sudo perf script | ./FlameGraph/stackcollapse-perf.pl | ./FlameGraph/flamegraph.pl > cpu.svg
```

> Ubuntu: `sudo apt install linux-tools-$(uname -r) linux-tools-generic`. Wide boxes in the SVG = where time goes.

---

## 51. Partial clone + sparse-checkout for huge repos

```bash
git clone --filter=blob:none https://github.com/org/monorepo.git   # history now, file contents on demand
git clone --filter=blob:none --sparse https://github.com/org/monorepo.git
cd monorepo
git sparse-checkout set services/api libs/common                  # only these dirs in the working tree
git sparse-checkout add docs
git sparse-checkout list
git sparse-checkout disable                                        # back to full tree
```

> `--filter=tree:0` is even lighter, for CI checkouts you won't browse history in.

---

## 52. Ship images without a registry

```bash
docker save myapp:1.4 | ssh user@server docker load
docker save myapp:1.4 | zstd -T0 | pv | ssh user@server 'zstd -d | docker load'   # compressed + progress
docker save -o myapp.tar myapp:1.4                                                # file for air-gapped hosts
```

---

## 53. OOM killer control

Choose who dies first when memory runs out. Score -1000 = never kill, +1000 = kill first.

```bash
cat /proc/<PID>/oom_score                              # current badness score
echo -1000 | sudo tee /proc/<PID>/oom_score_adj        # protect (e.g. sshd, database)
choom -p <PID>                                         # show
sudo choom -p <PID> -n 500                             # make it a preferred victim
choom -n 1000 -- ./batch-job.sh                        # start a sacrificial job
```

```ini
# systemd unit, persistent
[Service]
OOMScoreAdjust=-900
```

```bash
journalctl -k | grep -i 'killed process'    # who the OOM killer actually took
```

---

## 54. Keep a running job alive after logout (disown, reptyr)

Forgot to start tmux before a long job? Detach it without restarting.

```bash
# job running in the foreground: press Ctrl-Z, then
bg                 # resume in background
disown -h %1       # won't get SIGHUP when you log out
exit

# or pull it into tmux to keep watching
tmux new -s rescue
reptyr $(pgrep -f 'rsync -a')
```

```bash
nohup ./long.sh > long.log 2>&1 &     # start one that survives logout
setsid ./long.sh                      # fully detached from the terminal
tmux new -A -s work                   # better habit: attach-or-create
```

> reptyr says "ptrace: Operation not permitted"? `sudo sysctl kernel.yama.ptrace_scope=0` (temporarily).

---

## 55. Measure throughput and test ports (iperf3, nc)

```bash
iperf3 -s                         # on server B
iperf3 -c serverB -t 10           # upload from A
iperf3 -c serverB -t 10 -R        # download (reverse)
iperf3 -c serverB -P 4            # 4 parallel streams
iperf3 -c serverB -u -b 100M      # UDP: loss + jitter

nc -zv db.internal 5432           # is the port open?
nc -l 8443                        # server: listen (test a firewall rule before the service exists)
nc -v server 8443                 # client: connect and type
timeout 3 bash -c '</dev/tcp/db.internal/5432' && echo open   # no nc installed
```

> "Refused" = host reached, nothing listening. Timeout = usually a firewall silently dropping.

---

## 56. Drop scanners and unknown hosts in nginx (return 444)

Requests whose Host matches no `server_name` go to the default server (your first vhost if none is set). Make the default a black hole.

```nginx
server {
    listen 80 default_server;
    listen 443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;    # no certificate leaked for unknown names (nginx 1.19.4+)
    return 444;                 # close connection, no response
}
```

```bash
curl -v http://YOUR_IP/                      # -> Empty reply from server
openssl s_client -connect YOUR_IP:443        # -> handshake fails, no cert shown
nginx -T | grep default_server               # exactly one per port
```

> Optional: `access_log /var/log/nginx/junk.log;` inside the catch-all to watch what scanners try.

---

## 57. Per-folder git identity with includeIf

```ini
# ~/.gitconfig
[user]
    name = Nerunja
    email = me@personal.example
[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work

# ~/.gitconfig-work
[user]
    email = nerunja@company.example
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes
```

```bash
cd ~/work/some-repo && git config user.email        # -> work address
git config --show-origin --get user.email           # which file it came from
```

> Trailing `/` matters. `includeIf "hasconfig:remote.*.url:git@github.com:my-company/**"` switches by remote URL (git 2.36+). Signing keys (`user.signingkey`, `commit.gpgsign`) can go in the work file too.

---

## 58. Debug shell-less containers with a sidecar

Distroless/scratch images have no `sh`, `ps` or `curl`. Start a throwaway toolbox that shares the target's process and network namespaces.

```bash
docker run --rm -it \
  --pid=container:myapp \
  --network=container:myapp \
  nicolaka/netshoot

# inside the toolbox:
ps aux                         # myapp's processes
ss -tlnp                       # what myapp listens on
curl -s localhost:8080/health  # localhost = myapp's localhost
ls /proc/1/root/app/           # myapp's filesystem via /proc
```

**Which container is which:**
- `myapp` is the real container being debugged. It's already running and stays untouched.
- `nicolaka/netshoot` is the temporary toolbox (sidecar), started by `docker run --rm` and deleted on exit.
- `--pid=container:myapp` joins myapp's process namespace, so `ps aux` shows myapp's processes.
- `--network=container:myapp` joins myapp's network namespace, so `localhost` and `ss -tlnp` show myapp's ports.
- The toolbox does *not* share myapp's filesystem. You reach it through `/proc/1/root/...`, which works only because of the shared PID namespace.
- `myapp` must already be running: `container:myapp` only looks up that live container's namespaces. The command creates just the toolbox and joins it to them. It never starts, restarts or changes `myapp`, and fails if `myapp` isn't running. On exit, `--rm` deletes the toolbox and `myapp` carries on.

```bash
docker debug myapp                                                    # newer Docker CLIs, one command
kubectl debug -it pod/myapp --image=nicolaka/netshoot --target=app   # Kubernetes equivalent
```

---

## 59. Mount a remote folder over SSH (sshfs)

```bash
sudo apt install sshfs
mkdir -p ~/mnt/web1
sshfs web1:/etc/nginx ~/mnt/web1 -o reconnect,ServerAliveInterval=15
code ~/mnt/web1                    # edit with local tools, saves go to the server
diff -r ~/mnt/web1 ~/mnt/web2      # compare two servers
fusermount -u ~/mnt/web1           # unmount (macOS: umount)
```

```fstab
# /etc/fstab, mount on first access
web1:/srv  /mnt/web1  fuse.sshfs  noauto,x-systemd.automount,_netdev,reconnect,IdentityFile=/home/me/.ssh/id_ed25519  0 0
```

> Honors `~/.ssh/config` (ProxyJump, ControlMaster). Fine for interactive work; use rsync for bulk copies.

---

## 60. Find what holds a disk or port (fuser)

Fixes `umount: target is busy` and `bind: Address already in use`.

```bash
sudo fuser -vm /mnt/backup        # who uses this mount (c = cwd, F = open file)
sudo fuser -v 8080/tcp            # who holds port 8080
sudo fuser -k 8080/tcp            # kill them (SIGKILL)
sudo fuser -k -TERM 8080/tcp      # gentler
sudo fuser -ki 8080/tcp           # ask before each kill
sudo umount -l /mnt/backup        # lazy unmount (dead NFS/sshfs)
```

> Usual culprit: your own shell is `cd`'d inside the mount. Alternatives: `lsof +f -- /mnt/backup`, `ss -tlnp 'sport = :8080'`.

---

## 61. Request timing breakdown with curl -w

```bash
curl -o /dev/null -s -w \
'dns:     %{time_namelookup}s
connect: %{time_connect}s
tls:     %{time_appconnect}s
ttfb:    %{time_starttransfer}s
total:   %{time_total}s
code:    %{http_code}  size: %{size_download}B\n' https://example.com/
```

Values are cumulative: subtract the previous one for each phase (`ttfb - tls` = server think time).

```bash
curl -w @~/.curl-timing -o /dev/null -s URL                                     # format saved in a file
for i in {1..20}; do curl -o /dev/null -s -w '%{time_starttransfer}\n' URL; done | sort -n | tail -3
```

> Combine with `--resolve` to time each backend. `%{remote_ip}` / `%{http_version}` show who answered and how.

---

## 62. git stash beyond the basics

```bash
git stash push -m "debug logging" -- app/config.py   # one file, labelled
git stash push -p                                     # hunk by hunk
git stash push -u -m "with new files"                 # include untracked
git stash list
git stash show -p stash@{1}                           # full diff
git stash apply stash@{1}                             # apply, keep in list
git stash drop stash@{1}
git stash branch fix-retry stash@{0}                  # branch from where you stashed, always applies cleanly
git pull --autostash                                  # stash + restore around a pull/rebase
```

> Lost a dropped stash? `git fsck --unreachable | grep commit`, then `git stash apply <sha>`.

---

## 63. Bulk redirects with a map file

```nginx
# http {}
map $uri $redirect_to {
    include /etc/nginx/redirects.map;
    default "";
}

# server {}
if ($redirect_to) { return 301 $redirect_to; }
```

```
# /etc/nginx/redirects.map
/old-blog/hello-world     /blog/hello-world;
/products.php             /shop/;
/docs/v1/install          https://docs.example.com/install;
~^/team/(?<name>[a-z]+)$  /about/people/$name;
```

```bash
nginx -t && nginx -s reload
curl -sI https://site/products.php | grep -i location
```

> Use `$request_uri` to match query strings. Huge maps may need `map_hash_bucket_size 128;`. Test with 302, switch to 301 when sure.

---

## 64. Reclaim Docker disk safely

```bash
docker system df                                  # RECLAIMABLE column
docker system df -v                               # per image / container / volume
docker image prune -a --filter "until=168h"       # unused images older than 7 days
docker builder prune --filter "until=72h"         # old build cache
docker container prune --filter "label!=keep"
sudo du -sh /var/lib/docker/containers/*/*-json.log | sort -h | tail -3   # biggest logs
```

```json
// /etc/docker/daemon.json, then: sudo systemctl restart docker
{ "log-driver": "json-file", "log-opts": { "max-size": "50m", "max-file": "3" } }
```

> Log limits apply to newly created containers (`docker compose up -d --force-recreate`). `docker volume prune` deletes data: check `docker volume ls -f dangling=true` first.

---

## 65. Set operations on lists (comm)

Inputs must be sorted. Flags hide columns: `-1` only-in-A, `-2` only-in-B, `-3` in-both.

```bash
comm -23 <(sort -u inventory.txt) <(sort -u monitored.txt)   # in A, not in B
comm -13 <(sort -u inventory.txt) <(sort -u monitored.txt)   # in B, not in A
comm -12 <(sort -u a.txt) <(sort -u b.txt)                   # in both

# packages on prod but not on staging
comm -23 <(ssh prod "dpkg-query -W -f='\${Package}\n'" | sort) \
         <(ssh staging "dpkg-query -W -f='\${Package}\n'" | sort)

grep -Fxvf b.txt a.txt          # unsorted: lines of a not in b
sort -u a.txt b.txt             # union
```

---

## 66. Taming known_hosts

Fix "REMOTE HOST IDENTIFICATION HAS CHANGED" without disabling host-key checking.

```bash
ssh-keygen -R web1.example.com        # drop the stale key (handles hashed entries)
ssh-keygen -R 203.0.113.10            # and the IP
ssh-keygen -F web1.example.com        # is a key stored?
ssh-keygen -lf <(ssh-keyscan -t ed25519 web1.example.com 2>/dev/null)   # fingerprint to verify
ssh-keyscan -t ed25519 web1 web2 web3 >> ~/.ssh/known_hosts             # pre-trust a fleet (CI)
```

```
# ~/.ssh/config
Host *
    StrictHostKeyChecking accept-new   # auto-trust new hosts, still block changed keys
    UpdateHostKeys yes

Host 10.99.*                           # throwaway test VMs only
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
```

> Verify a changed key against the console / `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the server before accepting it.

---

## 67. Ask the kernel which route a packet takes

```bash
ip route get 8.8.8.8                          # interface, gateway and source IP actually used
ip route get 10.20.0.5 from 192.168.1.42      # what if the source were this IP?

ip -br addr           # one line per interface: name, state, IPs
ip -br link           # state and MAC
ip neigh              # ARP table (FAILED = nothing replied)
ip -s link show eth0  # error and drop counters
ip rule               # policy routing rules
```

> VPN "should" carry traffic but doesn't? Compare `ip route get <target>` before and after connecting. Gateway FAILED in `ip neigh` means a layer 2 problem (cable, VLAN, switch), not DNS or firewall. `ip -j ... | jq` for scripts.

---

## 68. systemd drop-in overrides

Change a service without touching the package's unit file; survives upgrades.

```bash
sudo systemctl edit nginx                # opens a drop-in; write only your changes
sudo systemctl restart nginx
systemctl cat nginx                      # original unit + drop-ins, with file paths
systemctl show nginx -p LimitNOFILE      # value in effect
systemd-delta                            # every override on the system
sudo systemctl revert nginx              # back to the package default
```

```ini
[Service]
LimitNOFILE=65535
Restart=on-failure
RestartSec=5
Environment=TZ=Asia/Kolkata
```

> To replace a list setting like `ExecStart=`, clear it with an empty `ExecStart=` line first, then add the new one.

---

## 69. Inspect crashes after the fact (coredumpctl)

```bash
sudo apt install systemd-coredump     # on Ubuntu this replaces apport

sleep 100 & kill -SEGV $!             # harmless test crash
coredumpctl list --since "2 days ago"
coredumpctl info sleep                # details and stack trace of the latest crash
sudo coredumpctl debug nginx          # open the latest crash in gdb
coredumpctl dump <PID> -o crash.core  # keep a copy; old dumps are auto-deleted
```

In gdb: `bt full` (stack with locals), `thread apply all bt` (every thread).

> `??` instead of function names: `export DEBUGINFOD_URLS="https://debuginfod.ubuntu.com"` before gdb. Core dumps contain process memory, possibly passwords and keys: treat them as secrets.

---

## 70. A whole repo in one file (git bundle)

```bash
# machine A: pack everything
git bundle create project.bundle --all
git tag -f last-bundle main                    # remember what was sent

# machine B: clone from the file
git clone -b main project.bundle project

# later, on A: only the new commits
git bundle create update.bundle last-bundle..main
git tag -f last-bundle main

# on B, inside the repo
git bundle verify ../update.bundle
git pull ../update.bundle main

git bundle list-heads update.bundle                    # what's inside
git bundle create backup-$(date +%F).bundle --all      # one-file backup
```

> Committed history only: no uncommitted changes, hooks or local config. Bundles are read-only; to send work back, bundle on B and pull on A. After cloning, `git remote set-url origin <url>`.

---

## 71. Prevent overlapping runs (flock)

```bash
# cron: skip this run if the previous one is still going
*/5 * * * * flock -n /tmp/sync.lock /usr/local/bin/sync.sh

flock /tmp/deploy.lock ./deploy.sh          # wait for your turn
flock -w 30 /tmp/deploy.lock ./deploy.sh    # wait at most 30 seconds
lslocks                                     # who holds which lock
```

Self-protecting script:

```bash
#!/usr/bin/env bash
exec 9>/tmp/myscript.lock
flock -n 9 || { echo "already running" >&2; exit 1; }
# ... rest of the script runs with the lock held
```

> The kernel releases the lock when the process ends, even after `kill -9`. Don't delete the lock file. Start background children with `9>&-` so they don't keep the lock. `-E 0` makes a skipped run exit 0. For root scripts, use `/run/lock`.

---

## 72. App authorizes, nginx sends the file (X-Accel-Redirect)

```nginx
location /download/ {
    proxy_pass http://127.0.0.1:8000;      # app decides who may download
}

location /protected/ {
    internal;                              # direct requests get 404
    alias /srv/private-files/;             # keep the trailing slash
}
```

```python
@app.get("/download/<int:file_id>")
def download(file_id):
    f = get_file_or_403(file_id, current_user)      # your permission check
    resp = Response()
    resp.headers["X-Accel-Redirect"] = f"/protected/{f.stored_name}"
    resp.headers["Content-Disposition"] = 'attachment; filename="report.pdf"'
    resp.headers["Content-Type"] = "application/pdf"
    return resp
```

> The header holds the nginx path, not the disk path. Take the filename from your database, never from the URL, and URL-encode it. Range requests work automatically. `X-Accel-Limit-Rate: 1048576` caps one download at about 1 MB/s.

---

## 73. Files out of a Docker build (--output)

Use Docker as a throwaway build machine: get files, not an image.

```dockerfile
FROM gcc:14 AS build
WORKDIR /src
COPY . .
RUN mkdir /out && gcc -static -O2 -o /out/hello hello.c

# an empty stage that holds only the result
FROM scratch AS artifact
COPY --from=build /out/ /
```

```bash
docker build --target artifact --output dist .
docker build --target artifact -o - . > result.tar      # tar stream

# grab a file from any published image without running it
printf 'FROM scratch\nCOPY --from=nginx:alpine /etc/nginx/nginx.conf /\n' | docker build -o ./out -
```

> Without the `scratch` stage you'd export the build image's whole filesystem. Needs BuildKit (default since Docker 23). `--platform linux/arm64` builds for ARM (needs QEMU or a cross-compiler).
