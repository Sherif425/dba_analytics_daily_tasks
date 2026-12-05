## Fix the ssh-agent warning (ssh-add) and run sudo over SSH with -t
DBA 21 is In progress. It's a short one (15 min). Done when: no "agent refused operation" message, and sudo vgs runs on db1, db2 and db3.

# Warm-up (2 min, from memory)

In ~/.ssh/config, what do Host db1, HostName and Port 6632 each do?
Earlier you watched the Atomicity lecture. What happens to a half-finished transaction after a crash?

Concept 1: what the ssh-agent does
Your private key is a file. Rather than reading that file on every login, SSH asks a background program, the agent, to sign the login for it. "Agent refused operation" means the agent holds the key but won't sign with it. The usual causes are:

the key file permissions are too open, or
the agent holds an old copy of the key that is now locked or out of date.

The fix is to tighten the permissions and load the key into the agent again.

# Concept 2: why sudo over SSH needs -t
ssh db1 sudo vgs runs the command without a terminal. If sudo needs your password, it has nowhere to show the prompt, so it fails. -t gives the command a terminal, so the prompt works.

# Steps (on your Ubuntu control box)

ls -l ~/.ssh/                 # private key should be -rw------- (600)
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_*         # private keys
chmod 644 ~/.ssh/id_*.pub     # public keys
ssh-add -l                    # what the agent holds now
ssh-add -D                    # clear it
ssh-add ~/.ssh/id_ed25519     # load again (use your key's name)
ssh db1 hostname              # should log in with no warning
for h in db1 db2 db3; do ssh -t $h sudo vgs; done

# Check: send me the output of the last two commands, or any error you get. If they're clean, I'll mark DBA 21 Done.

Where this shows up in the job: DBA and analytics engineering work both run commands across many servers (Ansible, deploy scripts, dbt jobs on a VM). A broken agent or a missing TTY is one of the most common reasons those runs fail.