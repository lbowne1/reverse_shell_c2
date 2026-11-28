# reverse_shell_c2

## Prerequisites

- Kali Linux with system Python 3.
- Paramiko installed on Kali VM through APT using Kali’s `python3-paramiko` package.

The development VM runs Python 3.9.10 and already has Paramiko 2.8.1
installed. If the grading VM already has `python3-paramiko`, no dependency
installation is needed.

## Setup
1. Fork this repository in the GitHub CLI.
1. Clone your forked repository on the attack machine. This should be your Kali VM.   
3. Update the config.py file with the following changes. DO NOT change any file names.
   `VICTIM_IP` is the IP of the machine you are installing the backdoor on.
   `ATTACKER_IP` is the IP of your machine.
   `REPO_PATH` is the link to your forked repository.
   *Ex:* `https://raw.githubusercontent.com/lbowne1/reverse_shell_c2`
4. Publish your changes.
5. On your Kali VM, open two terminals. From your `reverse_shell_c2` directory, run:
   `python3 listener.py`
6. On the other terminal, from `reverse_shell_c2`, run:
   `python3 start_script.py`
   
When the script has completed, the listening terminal will confirm that a connection has
been made. At this point, you have root access. There is no need to run the script again.
