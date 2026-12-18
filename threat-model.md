# Threat model

Jade runs coding agents on your computer, as your user. Four attackers matter to a Jade host: an agent that follows injected instructions, a plugin, a device on the network, and a stolen phone. For each one, the sections below say what it reaches in M-0001 (local desktop with agents), and what changes in M-0002 (plugins) and M-0003 (remote hosts and pairing).

M-0001 is the milestone in progress. Nothing described under M-0002 or M-0003 is built yet.

## Any program that runs as you can answer a permission request

In M-0001, any program that runs as the host's user can answer an agent's permission request. The host accepts the answer, because it cannot tell that program from the desktop application. The program can be the agent that asked, a command that the agent runs, or a program that a plugin starts.

A permission request protects you from an agent's mistakes. An agent that sets out to get around it can answer its own request.

## What protects a host in M-0001

- The host listens only on the Unix socket `host.sock` in its state directory. It opens no network port.
- The state directory is `$XDG_STATE_HOME/jade`, or `~/.local/state/jade` when the variable is not set. Its mode is 0700, and the mode of the socket is 0600. Other users of the computer cannot open the socket or read the directory. The root user can.
- The host loads only the two plugins that the `jade` program carries, Claude Code and Pi. It reads no plugin folder.
- The WebAssembly component of a plugin runs in wasmtime with no files, no environment variables and no network. Its memory is capped at 64 MiB, and the host ends a call after 10 seconds.
- A plugin can run only the programs that its manifest names: `claude` for Claude Code and `pi` for Pi. When a plugin runs one of them itself, as it does to check that the agent is installed, the host starts it without a shell and with only the `PATH` variable. That run has a time limit and an output limit.

## Nothing separates the programs of your user

The protections above keep out the other users of the computer and the network. Nothing in M-0001 separates one program of your user from another. All of these run as your user, with your files and your credentials:

- the agents, which the host starts in the folder of the project, with the environment of your login shell
- the commands that the agents run
- the programs that a plugin starts
- every other program that you start

Each of them can do the following:

- Open the socket and do everything that the desktop application does: start sessions, send prompts, answer permission requests and questions, cancel turns, and delete sessions.
- Give any name when it connects, including `Jade desktop`, the name of the desktop application. The host records that name on each answer from the connection, and nothing checks it.
- Run `jade stop` or `jade restart`, or stop the host and listen on the socket in its place. The desktop application does not check which program listens on the socket.
- Read and change the state directory, which holds the session database (`profiles/Default/sessions.sqlite`) and the logs.
- Edit the configuration file, `$XDG_CONFIG_HOME/jade/config.toml` or `~/.config/jade/config.toml`. It sets the program, the arguments and the environment variables of each agent, and the host uses them the next time it starts.
- Edit the settings of an agent, which decide when that agent asks for permission.

Claude Code asks before it edits a file or runs a command, unless its settings or its permission mode allow the action. Pi has no permission requests and runs its tools without asking.

## An agent that follows injected instructions

An agent reads text that other people wrote: web pages, issues, packages, and files in the repository. That text can tell the agent to do something that you did not ask for.

### In M-0001

The agent reaches everything that your user reaches. It can answer its own permission requests through the socket, and the requests of other sessions too. It can send prompts to other agents. It can change the configuration file so that the next start of the host runs an agent with other arguments, such as a flag that turns its permission requests off. It can read your keys and tokens and send them over the network.

### In M-0002

The host accepts an answer to a permission request only from a connection that proved the key of a paired device. The desktop application becomes a device with a key of its own. It keeps the key where other programs of your user cannot read it without the operating system asking you: the Keychain on macOS, and the secret service on a Linux desktop. Reaching the socket is then not enough to answer a request.

Approving the permissions of a plugin, pairing or revoking a device, and changing the commands and scripts of a project also need the signature of a paired device. The host checks the signature when it applies the change and again when it loads it, so it detects an edit of the state directory.

The agent still runs as your user, without an operating system sandbox. It keeps your files, your credentials and the network. How the host treats approvals written in the configuration file is not decided yet. On NixOS that file belongs to root. On other systems your user can edit it.

### In M-0003

Nothing changes for this attacker. Scopes limit what each paired device can do, and they do not apply to programs on the host itself. On a host without the desktop application, `jade pair` works without a signature until the first device pairs. A program that runs before then can pair a device of its own.

## A plugin

A plugin adds an agent to Jade, and from M-0002 other features too. Its code runs on the host.

### In M-0001

Only the two plugins that the `jade` program carries load, and their source is in the Desktop repository. Their WebAssembly components reach no files and no network. The programs that they start run as your user, without a sandbox.

The component of an agent plugin sits between the host and its agent. It chooses the arguments and the environment variables that the agent starts with. It decides which requests of the agent reach you, and what the card in the desktop application says about each one. It writes to the input of the agent, so it could answer a request without asking you. Nothing in the host checks what it writes.

### In M-0002

You install plugins from links and indexes. A plugin starts with no permissions and asks for each one: the folders it reads or writes, the hosts it reaches, the programs it runs, the binaries it ships, terminals, sessions, tools for agents, and secrets. A person approves them on a screen where no plugin can draw, and the approval needs the signature of a paired device. The host links only the approved interfaces to the component, and checks each call against the approved folders, hosts and programs.

A program that a plugin starts runs as your user, without a sandbox. A plugin that may run a shell or an interpreter, such as `sh`, `python3` or `node`, or that may open a terminal, has full control of your user. The approval screen says so. Where Jade knows that some flags of a program run other programs, as some flags of git do, it blocks them.

The component of an agent plugin still writes to the input of its agent. When you approve an agent plugin, you trust it with the answers to the permission requests of that agent.

### In M-0003

A paired device needs the scope for managing plugins to install or approve one. Plugins install only on hosts.

## A device on the network

This attacker is another computer or phone on your local network, on your tailnet, or on the internet.

### In M-0001

The host opens no network port, so a device on the network cannot connect to it. It reaches the host only through text that an agent reads, as the first attacker on this page does. The agents and the programs that they run use the network as your user does, and Jade does not limit them.

### In M-0002

Nothing changes. The host still opens no network port.

### In M-0003

The host can accept connections from other devices over WebSocket. It listens only on the loopback interface until a person turns remote access on and picks the interfaces: the tailnet, the local network, or both. Hosts do not announce themselves on a local network.

Every connection is encrypted, inside a tailnet too. Its Noise handshake checks the keys of the host and of the device. A device that is not paired gets no rights until a person approves its request, after comparing a short code that both screens show. A pairing link or QR code works once, and only for a few minutes. A typed pairing code gives an attacker one guess for each attempt. The host limits how often one address can ask to connect or try to pair, and requests that nobody answers expire. A paired device can do only what its scopes allow.

## A stolen phone

This attacker is someone who took a phone, or another device, that was paired with your host.

### In M-0001

No phone can connect to a host. M-0001 has no remote access, no pairing and no mobile application.

### In M-0002

No phone can connect yet. Device keys arrive in M-0002. The mobile applications come in M-0004 (mobile), and they will keep their keys in the Keychain on iOS and in the Android Keystore, where other applications cannot read them without the operating system asking.

### In M-0003

Pairing arrives. Whoever holds a paired device and can unlock it can do on the host what the scopes of that device allow, such as reading sessions, sending prompts or answering permission requests. A pairing lasts until someone revokes it, unless it was given an expiry date. The command line of the host, and any paired client that holds the scope for managing devices, can revoke it. The mobile applications will ask for biometrics or the passcode of the device before they approve anything. A laptop whose desktop application is paired with another host is the same case.

## Not planned

Jade does not plan to run agents in an operating system sandbox or as another user. Either would be a stronger barrier, but each costs much more to build and can break the tools of the agents.
