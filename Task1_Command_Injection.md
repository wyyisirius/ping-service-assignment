Task 1 – Basics of Command Injection

Q1. Example of command injection to print /etc/passwd
The program builds a command like this:

command = f"ping -c 4 {target}"
subprocess.check_output(command, shell=True)

Because it uses shell=True, an attacker can add shell characters inside the input. This makes the shell run a second command after the ping command.
The shell will run both commands. The second command could read /etc/passwd.


Q2. What are the two issues that made injection possible?

1. The program uses shell=True.
2. The program puts user input directly into the command string. There is no validation or filtering, so the user can insert anything.


Q3. How to fix it?
1. Avoid using the shell entirely.
2. Only allow real IP addresses or safe hostnames.



Q4. Safe implementation
To make the program safe, I added simple input validation and removed the use of shell=True.

The updated code:

import argparse
import subprocess
import ipaddress

def validate_target(target):
    try:
        ipaddress.ip_address(target)
        return target
    except ValueError:
        print("Invalid IP address")
        return None

def ping_device(target):
    safe_target = validate_target(target)
    if safe_target is None:
        return

    # run ping without using a shell
    cmd = ["ping", "-c", "4", safe_target]
    result = subprocess.run(cmd, capture_output=True, text=True)
    print(result.stdout)

def main():
    parser = argparse.ArgumentParser(description="Safe ping tool")
    parser.add_argument("target", type=str)
    args = parser.parse_args()
    ping_device(args.target)

if __name__ == "__main__":
    main()


Q5. How to confirm that injection is no longer possible?

To check that command injection is no longer possible, I would look at a few things.
First, I would review the code to make sure there is no shell=True and no string‑built commands.
Then I would test the program by giving it inputs that normally would be used for injection, like inputs containing ;, && or |. These should all fail and be rejected as invalid IP addresses.
I would also try some normal IP addresses to make sure the program still works correctly.
If the program only accepts real IPs and never runs extra commands, then I can be confident that the injection problem is fixed.
