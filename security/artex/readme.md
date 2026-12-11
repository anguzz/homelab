# ARTEX + DeepSeek Pentest Against My Home Lab
 
Repo:
 
- https://github.com/BaaRai/ARTEX
 
I wanted to test ARTEX with DeepSeek against my home lab, point it at my network with the instruction to go "buck wild," and see what kind of findings it produces. ARTEX has been all over the news lately, getting pointed to as responsible for breaches and CVEs. I do think the rate at which zero days are coming out right now is pretty unheard of, and the threat landscape is genuinely interesting, so this was a chance to get a feel for evaluating "AI powered pentesting" with DeepSeek as the backing model.
 
I ran this on my Windows desktop, mainly because I didn't feel like logging into my dev Mint VM. That machine is also part of the Proxmox environment I'd be pentesting, so for simplicity's sake I just did the whole thing on my desktop.
 
![ARTEX repo](01.5-artex.png)
 
## 1. Get DeepSeek credits and an API token
 
First thing was to buy DeepSeek credits at platform.deepseek.com. I signed up and grabbed 20 bucks worth, which is more than enough for a run like this.
 
![DeepSeek credits](01-deekseek.png)
 
I also generated an API token at https://platform.deepseek.com/api_keys. You need both the balance and the key, they're separate steps, and you only see the key once so grab it right away.
 
## 2. Clone the ARTEX repo and set up the env
 
Next was to clone the repo.
 
![Clone](02-clone.png)
 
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
 
![Docker compose output](03.png)
 
> My shell output got a bit messy when resizing, but this is more or less what the compose should look like.
 
You can also confirm all four containers are running in Docker Desktop.
 
![Docker Desktop containers](docker-artex.png)
 
## 4. Web UI setup
 
Open http://localhost:8787, enter the setup token, and generate a console password.
 
![Web UI setup](04-webUI.png)
 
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
 
![LLM create](05-a.png)
 
![LLM profile](05-b.png)
 
I also added a second profile here, basically just swapping the model to `deepseek-v4-pro`, to use in the worker rotation.
 
After filling it out I hit Test connection, got back `Connected - 739ms - deepseek-flash`, and hit Create. The profile then shows up with a "Set as active" button.
 
![LLM active](05-c.png)
 
(From this point I switched to dark mode, ouch my eyes.)
 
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
 
![New task](06-a-task.png)
 
![Task scope](06-b.png)
 
![Scope rule](06-c.png)
 
Interestingly, this failed the first time because the goal didn't explicitly name the target. I had to edit the goal to include "the hosts in 192.168.1.0/24" a second time before it would accept it, which is a nice little guardrail so workers can't be dispatched against an unrelated asset.
 
![Task create failure](06-fail.png)
 
## 7. Running
 
Once created, it started running. I expected it to take some time, so I planned to leave it going and see how far it got.
 
![Running](07-a-running.png)
 
From here I noticed a few agents at work: a main agent, a planner, a system audit, and the workers. The planner decomposes the goal and dispatches workers with intent numbers.
 
`Dispatched intent #7`
 
![Planner](07-b-planner.png)
 
I went into that worker and saw it had already run into a bunch of failures.
 
![Worker failures](07-c-workers.png)
 
I told it to resume, curious what it would try. It worked through a bunch of approaches, and I allowed the approvals it needed to continue.
 
![Resume and approvals](07-d-resume.png)
 
What worker #7 figured out was interesting. It was sitting on Docker bridge networks (172.20.0.3 / 172.19.0.3), while my target was 192.168.1.0/24. On Docker Desktop for Windows the containers run inside a WSL2 VM behind NAT, so they aren't directly on my physical LAN. The whole question was whether they could still route out to my 192.168.1.x devices (my Proxmox nodes and so on) through that NAT.
 
Turns out they can. The ICMP ping to the gateway failed, but when the worker switched to an `nmap -sn` TCP SYN sweep it punched right through the NAT and found live hosts: .10, .11, .13, and .66. Raw ICMP and ARP discovery don't cross the NAT, but TCP does, so no VM or firewall changes were needed. It reached my Proxmox stack fine.
 
While it was running I explored the dashboard at http://localhost:8787/dashboard/. It's pretty straightforward: you can see active tasks, an activity feed of what the models are doing and thinking, and findings.
 
I also poked at the skills page at http://localhost:8787/system/skills/, which ships with a bunch of built-in skills. That's pretty cool, I could probably write custom skills tuned for specific types of pentesting, or tricks of the trade I've picked up, and hand them to the models.
 
At this point I decided to let it run for 30 to 45 minutes and see what it could find.
 
## 8. Findings
 
Pending.
 