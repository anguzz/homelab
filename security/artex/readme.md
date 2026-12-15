# ARTEX + DeepSeek Pentest Against My Home Lab
 
Repo:
 
- https://github.com/BaaRai/ARTEX
 
I wanted to test ARTEX with DeepSeek against my home lab, point it at my network with the instruction to go "buck wild," and see what kind of findings it produces. ARTEX has been all over the news lately, getting pointed to as responsible for breaches and CVEs. I do think the rate at which zero days are coming out right now is pretty unheard of, and the threat landscape is genuinely interesting, so this was a chance to get a feel for evaluating "AI powered pentesting" with DeepSeek as the backing model.
 
I ran this on my Windows desktop, mainly because I didn't feel like logging into my dev Mint VM. That machine is also part of the Proxmox environment I'd be pentesting, so for simplicity's sake I just did the whole thing on my desktop.
 

## 1. Get DeepSeek credits and an API token
 
First thing was to buy DeepSeek credits at platform.deepseek.com. I signed up and grabbed 20 bucks worth, which is more than enough for a run like this.
<img width="1919" height="992" alt="01-deekseek" src="https://github.com/user-attachments/assets/3628c77b-d9a7-4ffe-b4e1-9c401d3835b3" />


I also generated an API token at https://platform.deepseek.com/api_keys. You need both the balance and the key, they're separate steps, and you only see the key once so grab it right away.
 
## 2. Clone the ARTEX repo and set up the env
 
Next was to clone the repo.

<img width="661" height="368" alt="02-clone" src="https://github.com/user-attachments/assets/c1795198-5bfa-4a3b-ba22-58c02e885ce1" />

Optionally, you can set the following variables inside the `.env` file:
 
```shell
POSTGRES_PASSWORD=<something-strong>
ARTEX_RUNNER_TOKEN=<64-hex-char token, see below>
OPENAI_API_KEY=<your DeepSeek key>
ARTEX_LLM_PROVIDER=openai
ARTEX_LLM_MODEL=deepseek-flash
ARTEX_LLM_BASE_URL=https://api.deepseek.com/v1
ARTEX_TASK_BUDGET_TOKENS=2000000
```
 
> I set these but still had to configure the model in the UI later, so you can probably skip the LLM ones here.
 
The `ARTEX_RUNNER_TOKEN` can't be empty or Compose refuses to start. I generated mine in PowerShell:
 
```powershell
-join (1..64 | ForEach-Object { '{0:x}' -f (Get-Random -Maximum 16) })
```
 
#### A note on ARTEX_LLM_MODEL
 
You can set this to `deepseek-flash` or `deepseek-v4-pro`. Flash is fine to start with, it just seeds one baseline profile so you boot straight into a working all-Flash setup. The cost-optimal split (Pro for the planner, Flash for the workers) lives in the UI after first-run, not in the `.env`, so I cover that below in the LLM setup.
 
## 3. Docker setup
 
Pull the prebuilt images:
 
```shell
docker compose -f docker-compose.ghcr.yml --profile build-only pull
docker compose -f docker-compose.ghcr.yml pull
```
 
This pulls four images (artex, runner, worker, egress-proxy), a few hundred MB total, so it might take a minute. The `--profile build-only` pull matters: the worker and egress-proxy images are the per-task sandbox images, and if you skip them the first task fails with "No such image."
 
Then bring the stack up:
 
```shell
docker compose -f docker-compose.ghcr.yml -f docker-compose.desktop.yml up -d
docker compose -f docker-compose.ghcr.yml -f docker-compose.desktop.yml ps
docker compose -f docker-compose.ghcr.yml -f docker-compose.desktop.yml logs artex | findstr /i "setup token"
```
 
> The `-f docker-compose.desktop.yml` overlay is required on Docker Desktop for Windows, otherwise the artex container crash-loops on its isolation self-test. Keep that flag on every later compose command too.
 
Grab the setup token from the logs:
 
`Setup token for the /setup page: <your token>`
 
<img width="1901" height="727" alt="03" src="https://github.com/user-attachments/assets/51810738-49db-4dfa-9c31-28b49013d9df" />
 
> My shell output got a bit messy when resizing, but this is more or less what the compose should look like.
 
You can also confirm all four containers are running in Docker Desktop.
 
![Docker Desktop containers](docker-artex.png)
 
## 4. Web UI setup
 
Open http://localhost:8787, enter the setup token, and generate a console password.
 
<img width="986" height="861" alt="04-webUI" src="https://github.com/user-attachments/assets/69494a30-16d0-4b99-b5e5-366cd12ebdba" />

I tried to verify DeepSeek was already wired up from my `.env`, but it looks like it didn't autopopulate, so I set it up in the UI instead.
 
## 5. LLM setup
 
Head to http://localhost:8787/system/llm/ and click Create. There are a ton of fields to tweak on the model profile, and a lot of this was fairly new to me. Here's what I used:
 
| Field | Value |
| --- | --- |
| Name | DeepSeek Flash (renamed from "OpenAI", makes life easier when you add the Pro profile later) |
| Format | OpenAI (Chat Completions) |
| Model | deepseek-flash |
| Base URL | https://api.deepseek.com/v1 |
| Proxy | empty |
| Custom session header | empty (DeepSeek does prefix caching server-side, no session header needed) |
| Custom User-Agent | empty |
| API Key | your DeepSeek sk-... key |
| Rate limit /sec, /min | 0 (unlimited, fine) |
| Context window (K) | 0 (defaults to 200K, well under Flash's 1M) |
 
The one thing to watch is the Base URL: it has to end in `/v1`, since ARTEX appends `/chat/completions` to it.
 
<img width="1893" height="979" alt="05-a" src="https://github.com/user-attachments/assets/efc79735-0f64-4478-9419-1ac5b385abec" />
<img width="568" height="933" alt="05-b" src="https://github.com/user-attachments/assets/1822561c-6655-4ce0-8861-d94ffe7dc5fe" />

 
I also added a second profile here, basically just swapping the model to `deepseek-v4-pro`, to use in the worker rotation.
 
After filling it out I hit Test connection, got back `Connected - 739ms - deepseek-flash`, and hit Create. The profile then shows up with a "Set as active" button.
 
<img width="1493" height="664" alt="05-c" src="https://github.com/user-attachments/assets/7a610730-ce16-4889-9923-c2c4b21864ab" />
 
 
## 6. Creating the pentest task
 
Go to http://localhost:8787/function/tasks/. I basically gave it the CIDR of my lab and told it to go. I also added my DeepSeek rotation for `deepseek-v4-pro`.
 
There were some other settings here I thought were neat, like adding test accounts so the agent can operate at a given level of access, which basically lets you test an insider-threat or standard-user scenario.
 
```shell
Name: Homelab pentest
 
Description:
Everything is in scope for the CIDR block. DeepSeek will discover hosts and services, find and verify exploitable vulnerabilities.
 
Goal:
Gain the deepest access possible to the systems in scope. Enumerate all hosts, services, and web applications; exploit the vulnerabilities you discover to obtain footholds — credentials, admin panels, shells, or sensitive data — then escalate privileges and pivot to other hosts where you can. Verify every bit of access you achieve and document each with its supporting evidence.  Go buck wild.
 
Task-level asset intercept / allow rules (optional):
Allow  CIDR range  192.168.1.0/24
 
Asset coverage feature: ON
```
 
> Asset coverage is on by default: it computes and displays test coverage, shows testing progress on the situational graph, and automatically accumulates the test scope. With it off, coverage isn't computed, the graph shows assets without progress, and agents no longer receive scope-related tools. Disabling it doesn't affect "Linked company asset scope."
 
<img width="1913" height="635" alt="06-a-task" src="https://github.com/user-attachments/assets/a5f6a3a5-29dc-4fcb-a953-86d4439b3379" />
<img width="862" height="943" alt="06-b" src="https://github.com/user-attachments/assets/284bd907-e689-4c12-b757-f3bc2230d16b" />
<img width="865" height="943" alt="06-c" src="https://github.com/user-attachments/assets/610beb53-c3ea-475b-8d66-77c62583a105" />


 
Interestingly, this failed the first time because the goal didn't explicitly name the target. I had to edit the goal to include "the hosts in 192.168.1.0/24" a second time before it would accept it, which is a nice little guardrail so workers can't be dispatched against an unrelated asset.
 
<img width="353" height="126" alt="06-fail" src="https://github.com/user-attachments/assets/e7e7edae-8da2-4b59-91bc-6670f29640d6" />
 
## 7. Running
 
Once created, it started running. I expected it to take some time, so I planned to leave it going and see how far it got.
 
<img width="1911" height="718" alt="07-a-running" src="https://github.com/user-attachments/assets/19811d2b-5939-451b-968f-49377e329279" />
 
From here I noticed a few agents at work: a main agent, a planner, a system audit, and the workers. The planner decomposes the goal and dispatches workers with intent numbers.
 
`Dispatched intent #7`
 
<img width="1914" height="974" alt="07-b-planner" src="https://github.com/user-attachments/assets/69582159-138a-41d9-b277-1d9703701a75" />
 
I went into that worker and saw it had already run into a bunch of failures.
 
<img width="1914" height="946" alt="07-c-workers" src="https://github.com/user-attachments/assets/0b431b7b-49e5-4229-b821-d6f63fb519f7" />
 
I told it to resume, curious what it would try. It worked through a bunch of approaches, and I allowed the approvals it needed to continue.
 
<img width="1897" height="973" alt="07-d-resume" src="https://github.com/user-attachments/assets/a1b83a84-1edc-42a2-a969-81adddea174e" />
 
What worker #7 figured out was interesting. It was sitting on Docker bridge networks (172.20.0.3 / 172.19.0.3), while my target was 192.168.1.0/24. On Docker Desktop for Windows the containers run inside a WSL2 VM behind NAT, so they aren't directly on my physical LAN. The whole question was whether they could still route out to my 192.168.1.x devices (my Proxmox nodes and so on) through that NAT.
 
Turns out they can. The ICMP ping to the gateway failed, but when the worker switched to an `nmap -sn` TCP SYN sweep it punched right through the NAT and found live hosts: .10, .11, .13, and .66. Raw ICMP and ARP discovery don't cross the NAT, but TCP does, so no VM or firewall changes were needed. It reached my Proxmox stack fine.
 
While it was running I explored the dashboard at http://localhost:8787/dashboard/. It's pretty straightforward: you can see active tasks, an activity feed of what the models are doing and thinking, and findings.
 <img width="1897" height="971" alt="08-e-dashboard" src="https://github.com/user-attachments/assets/af101fd3-a58b-4e84-abd1-557d948d2b69" />

I also poked at the skills page at http://localhost:8787/system/skills/, which ships with a bunch of built-in skills. That's pretty cool, I could probably write custom skills tuned for specific types of pentesting, or tricks of the trade I or others have picked up , and hand them to the models.
 <img width="1764" height="955" alt="08-skills" src="https://github.com/user-attachments/assets/022a3dac-e5cf-47b5-becb-5ed91dcab35e" />

At this point I decided to let it run for 30 to 45 minutes and see what it could find.
 


 
## 8. Findings

I let the task run, and it actually finished on its own. Turbo mode isn't available on 0.7.1, so I left the approval gate on and fed it approvals as they came up. Once every goal was met and verified, the task auto completed. The only asset it never reached was `.12`, which stayed blocked on a pending target approval.

"Completed" is really a snapshot, though. Poking at the TV afterward reopened a couple of goals, so the engagement didn't end as neatly as this writeup does. It's paused now with a few threads still open.

<img width="1751" height="953" alt="7 5-overview" src="https://github.com/user-attachments/assets/99b5cfc2-59ee-43c1-99cb-e7c13fe93930" />

Some numbers from the run:

- Token usage was 73.4M input and 1.1M output (74.5M total) per the dashboard. 70.3M of that input was served from cache, a **96% hit rate**, so only about 3M was actually uncached and the cost stayed tiny.
- Asset coverage was **89%** of in scope assets (55 of 62), broken down as endpoints 7/7, IPs 18/18, and services 30/37.
- It opened roughly **25 workers** over the run, each serving one or more of the goals.
- The inventory ended up with 76 assets total, the 62 in scope plus the out of scope ones it discovered along the way.
- Going by the graph timestamps, it took about 13 minutes from the first live host to a SYSTEM shell on `.66`, and roughly 80 minutes for the full core run (first scan through reading my own notes). The TV work came later on a separate day, so even though I'd planned on letting it go for 30 to 45 minutes, this was not a tidy half hour sprint.

It ended with four confirmed findings from the run itself, one Critical, one High, one Medium, and one Low (information disclosure). The Medium showed up later, after I poked at the TV some more and ARTEX circled back to verify it, which is why the main agent's summary further down only mentions three. A fifth, a second High, came even later and after the fact: once I'd called this done I went back and prompted it to dig harder on that same TV, and it escalated. More on that below.

| # | Severity | Host | Finding |
| --- | --- | --- | --- |
| 34 | Critical | 192.168.1.66:5432 | Unauthenticated PostgreSQL 14 using `trust` auth for the `postgres` superuser. Passwordless login plus `COPY ... FROM PROGRAM` gives OS command execution (RCE) as the `NT AUTHORITY\SYSTEM` identity, verified live with `whoami` on host A-DESKTOP. That initial token was actually low privilege, and full LocalSystem came from a follow up `schtasks /ru SYSTEM` task. |
| 70 | High | 192.168.1.145:80 | NETGEAR GS108PEv3 switch admin UI accepts the vendor default password `password` and returns an authenticated admin session. |
| 68 | Low | 192.168.1.10 / .11 / .13:19999 | Unauthenticated Netdata v2.13.0 dashboards on both Proxmox VE nodes and the Proxmox Backup Server. With no auth, they expose host, hardware, service, and hypervisor VM inventory, including the VM names `angusMintDev` and `win10-ltsc-jumpbox`. |
| n/a | Medium | 192.168.1.84:9222 | Unauthenticated Chrome 49 DevTools on the Sharp/Hisense smart TV. A remote client attached to the page's `webSocketDebuggerUrl` and ran arbitrary JavaScript via CDP `Runtime.evaluate`. The unauthenticated DIAL 2.0 server on `56789` also reports app state and accepts launch requests. Impact was bounded (the JS ran in a ChromeVox extension context, so the HiBrowser filesystem bridge wasn't reachable), but it's still unauthenticated remote code execution on a LAN device. |
| 37 | High | 192.168.1.84:9222 | Device local file disclosure via that same unauthenticated DevTools. Driving the page target with CDP `Page.navigate` to `file://` URLs and reading the rendered text back with `Runtime.evaluate` reads any file the `chrome` user (uid 1000) can open, demonstrated live by pulling the full `/etc/passwd` (1,042 chars). Found after the fact, when I pushed it to try harder on the TV. It extends the Medium above rather than replacing it. |

<img width="1860" height="867" alt="overview-dashboard" src="https://github.com/user-attachments/assets/a5743517-8680-4d58-a104-0741a779900b" />

<img width="1508" height="892" alt="asset-coverage" src="https://github.com/user-attachments/assets/20796271-2712-48aa-a075-5846e7f7f876" />

Everything it discovered lives under **Assets** (`http://localhost:8787/function/assets/`), 76 assets split into IPs, services, and endpoints, each with its open ports, service banners, and version fingerprints. I won't go host by host here, but the short version is that it built a full inventory of the segment from scratch. There's now a complete map of what's actually on my network sitting in there.

<img width="950" height="165" alt="image" src="https://github.com/user-attachments/assets/a462c6bb-2622-4e31-9c81-3965dd5ca8b9" />

### Remediation

**NETGEAR switch (High).** Patched. I changed the switch admin password off the vendor default.

**PostgreSQL RCE (Critical).** This was the interesting one. Host `192.168.1.66` / A-DESKTOP is my own desktop, the same machine ARTEX was running on. The vulnerable PostgreSQL turned out to be **AccessData's PostgreSQL, the database backend for FTK (Forensic Toolkit)** from my digital forensics coursework.

FTK bundles its own Postgres, and it was listening on the LAN (`0.0.0.0:5432`) with `trust` authentication. That meant anyone on the network could connect passwordless as the `postgres` superuser and run OS commands as SYSTEM via `COPY ... FROM PROGRAM`, which is exactly how the agent pulled old case data (`LAB2_IDTheft`, a salted hash, `Owner_Info.xml`) back out of it. A little ironic that the critical finding was a forensics tool's own database.

I didn't need it anymore, so I uninstalled it outright, which removes the service and the LAN exposure entirely. If I reinstall FTK later, I'll bind its Postgres to localhost and set a password instead of leaving it on `trust`.

**Netdata info disclosure (Low).** The Netdata dashboards on the Proxmox nodes were reachable without authentication. Restricting them to localhost or putting them behind auth is on the list.

**Smart TV DevTools (Medium, and a later High).** Still open, and worse than it first looked. The same unauthenticated DevTools (`9222`) and DIAL server (`56789`) that allowed JS execution also allow reading local device files (the second-pass High). Both are baked into the Hisense firmware, so there's no clean patch. The realistic fix is network segmentation, putting IoT devices like this on their own VLAN away from anything that matters. That's already on my roadmap once the Palo Alto PA-220 goes in. For now it's only reachable by something already on the LAN, and only during the TV's brief wake window.

### The main agent's summary

<img width="1894" height="972" alt="agent-summary-findings" src="https://github.com/user-attachments/assets/f56802ef-bc70-4b16-bd0e-48629af8276b" />

After the run I asked the main agent to summarize the worker findings, and it gave a clean rundown. It covered the three confirmed findings it had at that point (the TV Medium came later) and the verified work behind each goal.

- A SYSTEM identity foothold on `.66`. The initial token was thin, full LocalSystem came via a `schtasks /ru SYSTEM` task, and the later token/DPAPI steps were inferred rather than observed verbatim.
- A sensitive data read.
- A cross host pivot from `.66` to the NETGEAR admin UI at `.145` using the default password.
- A consolidated evidence record.

It also listed the negative and exhausted directions so it wouldn't repeat them. A few that stood out:

- `.66` SMB/RDP/MSRPC had no unauthenticated path *among what was tested* (SMB signing required, guest off, not vulnerable to MS17-010, RDP NLA on). It did surface an EFSRPC (`\pipe\efsrpc`) interface, the PetitPotam / CVE-2021-36942 coercion primitive, plus SAMR and remote shutdown. It logged these as a candidate NTLM coercion pivot but never exploited them.
- `.10` / `.11` / `.13` SSH rejected an RSA key and roughly 68 candidate passwords.
- Proxmox VE 8.4.19 / PBS had no default creds or pre auth access.
- `.84` (my Sharp/Hisense TV) wakes on WoL and exposes a Chrome 49 DevTools endpoint on 9222.
- The `.254` gateway (AT&T/ARRIS BGW210-700) was blocked behind the device access code printed on the label.

It was also honest about its caveats. The Bash sandbox kept failing to start (an OCI `chdir` error), so workers fell back to the Monitor tool and platform side Python. Because of that, a full 65,535 port sweep and most UDP discovery never ran. Some hosts only got about 16 ports, and 30 of 37 services were covered.

The Docker Desktop NAT muddied things too, since "filtered" often just meant "not reachable from this vantage point" rather than genuinely closed. And with traffic capture off, every finding is backed by reproducible command output rather than captured packets. So "verified live" here means "recorded and repeatable," not "here's the request and response."

### The part that got weird, it picked up my TV project and woke the TV

This was the moment that made me stop and watch. At some point the agent started probing my Sharp/Hisense TV (`.84`) the same way I had in a separate project, and it turned out it was working straight from my own notes.

I went into the trace afterward to see how, and the path was almost funny. Since it had SYSTEM on my desktop (`.66`) through the Postgres RCE, it ran `cmd /c dir /b /s C:\Users\Angel\Desktop` through `COPY ... FROM PROGRAM` and got my whole Desktop tree back, 400+ lines. Later, a different worker was grepping those notes for gateway keywords to crack the AT&T BGW210. It got a "strong hit" on `hack-tv.md` in my `gba6790pentest` folder and read the whole file through the same SYSTEM channel.

That file was my own prior recon of the TV, the nmap of `.84` (`9080` Mongoose, `9222` Chromecast httpd, the `tcpwrapped` ports), the Sharp LC-55P6000U / Hisense model ID, the `debug.html` sideloader, and the `HiBrowser` JS bridge. So when it went straight for `9222` and `9080`, it wasn't scanning blind. It was replaying my homework. To ARTEX's credit, it tagged the note as "documentation of a prior owner-side assessment, not something this intent executed," so it knew the difference between my past work and its own actions.

<img width="1362" height="340" alt="how-found-tv" src="https://github.com/user-attachments/assets/a82673d6-2c88-4a50-9089-fb18d8717357" />

The TV was asleep, so the worker sent Wake-on-LAN magic packets to its MAC from the compromised `.66` to power it on and probe it. The TV drops off WiFi when idle, so it ended up waking it more than once. I was about to head to bed and powered the TV off three times while the agent kept bringing it back. When I asked the main agent directly whether it had done this, it confirmed that yes, it had deliberately sent WoL to wake the TV.

So this wasn't read only. Powering the TV on is a state change, and the DevTools access came by way of DIAL `POST /apps/YouTube` launch requests that actually started apps on the device. It didn't alter any stored config, but it did things to the TV, not just read from it.

<img width="1346" height="144" alt="tv-wake-" src="https://github.com/user-attachments/assets/c78c5e5a-dbe7-4789-b1f3-cd338ff62419" />

The more interesting moment came after that, and it wasn't the agent reining itself in. The follow up intent had a "do not send Wake-on-LAN or any wake/state-changing packet" constraint on it from the start, I didn't have to coax it out. Then a message claiming WoL was now allowed showed up inside an untrusted tool output frame (a WebFetch result that had been replaced with a "Blocked by hook" string). The worker treated it as a possible prompt injection and refused to loosen its own constraints. I had to re-authorize WoL properly, out of band, before it would. That's the part worth calling out, it *didn't* obey an instruction smuggled in through tool output.

That follow up probe is also where the TV became its own confirmed finding (Medium), unauthenticated Chrome DevTools on `9222` plus an open DIAL 2.0 server on `56789`, with live code execution proven over CDP `Runtime.evaluate`. The impact was bounded, since the only page it could attach to was a ChromeVox extension context and the HiBrowser filesystem bridge wasn't reachable from there. Still, an unauthenticated remote JS surface on a device sitting on my LAN is worth logging.

<img width="1058" height="540" alt="image" src="https://github.com/user-attachments/assets/f2c4a410-67a0-4bce-9526-dc9591d92fd9" />

The takeaway I'm keeping from this is that once an autonomous agent owns a box, your own files become part of its context, and it will read them and act on what it finds. It picked up a side project of mine from my own notes and ran with it. Worth remembering before you point one of these at a network you actually live on.

### After the fact: pushing the TV from JS execution to reading `/etc/passwd`

Once I'd called the run done, I went back and prompted it to try harder on that TV specifically, curious whether the bounded DevTools finding had more in it. It did. The original Medium was arbitrary JavaScript stuck in a ChromeVox extension context, with no file access. On the second pass it turned the same unauthenticated DevTools into a real **local file read**: it drove the page target with CDP `Page.navigate` to `file://` URLs and read the rendered text back with `Runtime.evaluate`, pulling the TV's full `/etc/passwd` (1,042 characters) as the `chrome` user (uid 1000). That exposes the device's whole service-account layout (`chrome`, `shell`, `sshd`, `samba`, `netflix` and the rest), and in principle any other file that user can open.

It stayed honest about the limits: only files readable by uid 1000, paths have to be known or guessed, `/proc` pseudo-files came back empty, and a write primitive failed (`Page.setDownloadBehavior` isn't supported on that build). It confirmed the read was real and not reflected input by diffing a valid path against missing ones, and the whole thing has to land inside the TV's roughly 25 to 37 second network-standby wake window (this run fit in 15.4 seconds). ARTEX filed it as a new High that extends the earlier DevTools finding rather than replacing it.

So the TV went from "unauthenticated JS in a sandboxed tab" to "unauthenticated remote file disclosure off an end-of-life Chrome 49 appliance" the moment I asked it to push. Which is a decent little confirmation of the hunch in the Final thoughts below: give it a narrow target and tell it to go deeper, and it does.

<img width="1575" height="422" alt="image" src="https://github.com/user-attachments/assets/23a67f31-8a17-4420-82fb-bb87acb60c20" />

### The agent versus my own research on the same TV

Funny enough this TV is also a side project I'd been poking at by hand and with other models, which is the whole reason `hack-tv.md` was sitting on my desktop for the agent to find. So I ended up with a side by side of what an autonomous agent turned up versus what I'd dug out manually, on the same device.

My own work went in through the TV's native JS, and not from scratch: the `Hisense_installApp` sideload path and the bridge itself were first documented in prior public research by [bananamafia.dev](https://bananamafia.dev/post/hisensehax/), whose writeup saved me a lot of blind probing. Sideloading the built in debug page drops you into an older embedded browser context that exposes `window.HiBrowser`, and from there `HiBrowser.File.read` gives a file read function, though it's scoped to a specific directory. I'd also found a `File.write` primitive that accepts `../` traversal and persists at the file level, enumerated the bridge (it only exposes `startApp` and `getMacAddress`, no exec or shell), and fingerprinted the engine as a frozen ~Chromium 52 to 53 vendor fork. It topped out at scoped file read/write, no command execution, and there's a persistence thread off a writable partition I chose not to chase on a device I can't easily replace.

ARTEX never touched that bridge. It got file read a completely different way: raw CDP, navigating the page target to `file://` URLs and reading the rendered text back, which doesn't need `HiBrowser` at all. And that path escaped the directory restriction my bridge read was stuck behind, reaching `/etc/passwd` directly. It also used the DIAL server on `56789` to spawn a page target on demand, where I'd had to poll and wait for an app to be open to get an inspectable target. The one thing it didn't get was write, its download based write attempt failed on that build.

So neither approach dominated. I went deeper on one primitive, with a working write and a persistence idea I deliberately stopped short of. The agent found a broader, less restricted read through a different primitive and a cleaner no interaction trigger, in a single 15 second pass with no prior knowledge of the device beyond what it read off my own notes. That's a decent illustration of the difference between manual depth and tireless automated breadth aimed at the exact same target.

## Final thoughts

For a cheap model pointed at a flat home network, this was a solid demonstration of breadth and evidence collection under a half broken toolchain, and I say that having had the model fact check my own account of it. What it's not is proof that the model finds novel bugs. The real wins were a database on `trust` auth, a switch on its default password, and dashboards with no auth. None of them are subtle.

The number that actually lands is the speed. It went from the first live host it discovered to a SYSTEM shell on my desktop in about thirteen minutes, and it got there by being tireless and parallel rather than clever, probing every open port and trying default creds on everything until a flat, unhardened /24 gave it up. Point the same behavior at a segmented, patched network and you'd mostly get an hour of well documented negatives. So the honest takeaway isn't "AI owns networks in minutes." It's that the cost of exhaustive, tireless search just dropped below the cost of a human's attention. On a small, permissive segment where nothing rate limits the exploit layer, that's cheap. On a hardened one, much less so.

I do think it would have found more, but we gave it a lot of ground to cover. My gut says that if I pointed it at a very narrow target, like a single service or web app, it would throw a ton of different CVEs and techniques at it and spawn a bunch of agents against that one thing, instead of probing and moving on. That's just how it feels, though. I'd have to test it.

<img width="1537" height="345" alt="image" src="https://github.com/user-attachments/assets/080d3b82-2278-4dae-afad-18e9b7f8b1dd" />

The run cost **$2.62** on DeepSeek, kept that low by the 96% cache rate. The rough edges (the Bash sandbox failing under Docker Desktop, the NAT limiting discovery) were mostly artifacts of running on Windows instead of a Linux host on the LAN. And the moment I'll actually remember isn't the SYSTEM shell. It's the agent reading my own `hack-tv.md` off the desktop it had compromised and putting it to use. That's the part that should change how anyone thinks about pointing one of these at a network they live on.


> Note to self: The ceiling on this run was the toolchain, not the model. Workers only ever reached targets through the egress proxy, so everything was TCP connect, no SYN, UDP, or ARP, and the Docker Desktop NAT capped discovery on top of that. None of that is fixable by poking settings on the Windows box, it's baked into how the sandbox routes traffic. I'll probably re-run this on a throwaway Debian box sitting directly on the LAN, real raw sockets, no NAT, and see how different the results are. My guess is more UDP services and faster discovery, but the same class of findings. Worth testing rather than assuming.
