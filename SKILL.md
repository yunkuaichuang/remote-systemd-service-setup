---
name: remote-systemd-service-setup
description: Move a user run service to systemd
---

# Move a user run service to systemd

## Resolve each address from where the service runs

- Determine for each node whether the central controller runs on that same machine or on a remote machine before you write any address.

- Use the loopback address only for a node that shares a machine with the central controller.

- Use the remote address for every other node, and never copy an address from one node to another without rechecking where that node runs.

- Ask the user to show the current process list and the listening port before you change an address, and treat a stale board value as the last report rather than live state.

## Hand over one service at a time in port safe order

- Build the unit file first and verify it with cat before you stop the old process.

- Stop the old process and start the new service immediately when the service owns a fixed port that only one process can hold.

- Allow overlap only when the old and new processes do not share a port or a data file.

- Verify the new process by its process id and its journal, and never count a grep line as a running process.

- Finish and verify one service before you start the next service, so a failure points to the service you just changed.

## Present pasted commands so they cannot be misread

- Wrap a multi line unit file in a heredoc with a quoted delimiter, and give cat verification as a separate step before start and enable.

- Give one command per message, with no label prefix on the same line as the command, so the user cannot paste a label as a command.

- Label log output clearly as output to read, never as a command to run, and say which lines are not commands.

- Reissue the command in heredoc or single line form when the user reports command not found for a section header or a log line, instead of repeating the same text.

## Preserve configuration across the startup change

- List every configuration source before you change the startup method, including unit environment, shell environment, a database settings page and files.

- Treat a setting that lives only in the old shell environment as lost after the switch, and reenter it through the new startup method or a persistent store before you close the task.

- Check journal warnings after the first start, and verify the settings page or live behavior for each warning.

- Close a conversion only after a live check shows the service online and its configured channels present, not after the unit merely starts.

- Keep a dated backup of the old service file before you deploy, and leave data files untouched.


## Alternatives for better results

- Ask the user to run a short live check from the board or client after each node, instead of trusting a running process alone.

- Defer an unrelated alert rule change during a migration, so the migration outcome stays attributable.

- Check the address and the port first when a node stays offline after the new process starts, before you rebuild the unit.
