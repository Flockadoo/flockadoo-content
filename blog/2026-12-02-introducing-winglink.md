# Introducing Winglink

![Six machines in a Team Flock, each wired directly to every other](../images/winglink-cover.png)

Some models need more than one GPU. A Team Flock lets several machines serve one model together, and Winglink is the private network that joins them.

## Why a flock needs its own network

When a model is split across machines, those machines talk to each other all the time while they answer a request. They need a private, direct path between them.

Most providers' machines sit behind a home or office router with no open ports. Asking everyone in a flock to set up a VPN, open firewall ports or swap network keys is where most multi-machine setups fall over. We wanted joining a flock to take a join code and nothing else.

## What Winglink does

Winglink gives every Team Flock its own private network:

- **No open ports.** Each machine opens its connection outbound, so nothing on your router changes.
- **Encrypted.** Traffic between the machines runs over WireGuard.
- **One network per flock.** Machines in another flock cannot see yours, and yours cannot see theirs.
- **Nothing new to paste.** The master joins with its provider API key. A worker joins with the join code the owner approved.

![The machines in a flock talk to each other directly. Flockadoo reaches only the master, over the client's own connection](../images/winglink-network.png)

Flockadoo still sends requests to the master over the connection the client already opens. Workers do not take requests themselves: their engines join the master's and help it run the model.

> If you run a single machine, nothing changes. Winglink is only for Team Flocks.

## What you will see

Run `flockadoo setup` on a Team Flock machine and setup installs Winglink and joins the flock's network:

```text
Downloading winglink
Starting winglink
Joining Winglink
Winglink address: …
```

On Linux, setup asks for your password once, to create the `winglink0` network device. After that, the client's status page shows this machine's **Winglink IP** and how many **Peers** are online.

## Built on open source

Winglink's client is a fork of Tailscale's open-source client. Its control server is a fork of Headscale that runs one network per flock. Both are public on GitHub: [Flockadoo/winglink](https://github.com/Flockadoo/winglink) and [Flockadoo/winglink-control](https://github.com/Flockadoo/winglink-control).

## Get started

Team Flocks run on Linux with an NVIDIA GPU. The [Team Flocks guide](https://docs.flockadoo.ai/provider/team-flocks/) walks through creating a flock, inviting machines and starting the model.
