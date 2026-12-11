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
 
Pending.
 
