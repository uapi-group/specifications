---
title: UAPI.21 Checkpoint/Restore Notification [DRAFT]
category: Interfaces
layout: default
version: 0.1
SPDX-License-Identifier: CC-BY-4.0
weight: 21
aliases:
- /UAPI.21
- /21
---

# UAPI.21 Checkpoint/Restore Notification

| Version | Changes       |
|---------|---------------|
| 0.1     | Initial draft |

[!WARNING]
This specification is still in draft state.

Checkpoint/restore tools such as [CRIU](https://criu.org) save the state of running processes to disk and later re-create the processes from that state, possibly on another host and possibly more than once. This is transparent to the processes: they are not told that it happens.

Transparency is not always what an application wants. Before a checkpoint, an application may want to remove secrets from memory so that they are not written to the checkpoint image, or release caches so that the image is smaller. After a restore, an application may need to generate new keys, reseed a random number generator, reconnect to a peer, or re-read the wall clock, because several copies of it may now exist or because an arbitrary amount of time has passed.

This specification defines how a process requests a signal before it is checkpointed and after it is restored, and how it reports that it is ready to be checkpointed. The process states its request in the name of a memfd that it keeps open, so no IPC connection to the checkpoint/restore tool and no library is needed.

## Relationship to Other Specifications

[UAPI.14 VMGenID](vmgenid.md) addresses the same problem for virtual machines. It lets the software in a guest detect that the virtual machine was restored from a snapshot or a backup, or was cloned, so that it can take protective measures such as reseeding random number generators, regenerating unique identifiers or invalidating cached state. [UAPI.13 VMClock](vmclock.md) lets a guest keep its clock accurate across such events and across live migration, and contains a generation counter that changes under the same conditions as the VMGenID.

Both describe the interface between the hypervisor and the guest operating system. They do not apply when individual processes or containers are checkpointed and restored inside a running system, because no virtual machine is restored and the generation ID does not change. This specification covers that case and notifies the affected processes directly.

It differs from VMGenID in two ways:

* It also notifies a process before the checkpoint. VMGenID has no counterpart to this, because a snapshot of a virtual machine is taken without the cooperation of the guest.
* The restore signal is sent on every restore. VMGenID does not change on live migration, where exactly one copy of the virtual machine continues to run. A tool that restores processes generally cannot know whether a checkpoint is restored once or several times.

## Terminology

The *tool* is the program that performs the checkpoint or the restore.

A *participating process* is a process that fulfils the conditions of the section "Participation" for the operation in question.

The *declaration* of a process is the text defined in the section "Declaration".

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals, as shown here.

## Declaration

A process declares its request by holding an open file descriptor that was created with `memfd_create()` and whose name is

```
checkpoint-restore:KEY=VALUE[,KEY=VALUE]...
```

The name starts with the literal prefix `checkpoint-restore:`. The rest is a list of `KEY=VALUE` pairs separated by commas, without whitespace.

A key consists of the characters `A` to `Z`, `0` to `9` and `_`. A value ends at the next comma or at the end of the name, so a value cannot contain a comma. It MAY contain `=`. The character `%` MUST NOT be used in a value; it is reserved so that a later version can define an escape sequence for values that need a comma, such as file system paths.

The following keys are defined:

| Key                 | Value                        | Default if absent |
|---------------------|------------------------------|-------------------|
| `CHECKPOINT_SIGNAL` | signal name                  | no signal         |
| `CHECKPOINT_WAIT`   | seconds, decimal integer ≥ 0 | 10                |
| `RESTORE_SIGNAL`    | signal name                  | no signal         |
| `RESTORE_WAIT`      | seconds, decimal integer ≥ 0 | 0                 |

For example:

```c
memfd_create("checkpoint-restore:CHECKPOINT_SIGNAL=SIGUSR2,CHECKPOINT_WAIT=20,RESTORE_SIGNAL=SIGUSR1", MFD_CLOEXEC);
```

`CHECKPOINT_WAIT` has no effect without `CHECKPOINT_SIGNAL`. `RESTORE_WAIT` has no effect without `RESTORE_SIGNAL`. The checkpoint pair and the restore pair are independent of each other; a process MAY declare only one of them.

The tool MUST ignore keys that it does not know, so that later versions of this specification can add keys (see "Future Extensions"). If a key appears more than once, the tool MUST use the first occurrence.

The kernel limits the name of a memfd to 249 bytes. The size of the memfd is used for the readiness report (see "Reporting Readiness"). The content of the memfd has no meaning in this version: the tool MUST NOT interpret it and MUST NOT modify the file. This keeps the content available for later versions (see "Future Extensions"). The seals of the memfd have no meaning. A process that reports readiness MUST NOT add a seal that prevents it from changing the size.

A process MUST NOT hold more than one memfd whose name starts with the prefix. If it does, it is unspecified which one the tool uses.

The declaration is in effect for as long as the file descriptor is open. A process withdraws it by closing the file descriptor and changes it by closing the file descriptor and creating a new memfd.

### Reading the Declaration

On Linux the tool reads the declaration from the symbolic links in `/proc/<pid>/fd/`. For a memfd the link target is `/memfd:<name> (deleted)`. The tool SHOULD verify that the file descriptor refers to a memfd and not to a regular file with a similar path.

The declaration is not public. The kernel only lets a reader resolve the links in `/proc/<pid>/fd/` if the reader is allowed to inspect the process:

* A reader with the same user ID and group ID as the process can read the declaration, unless the process is not dumpable. A process is not dumpable after it has executed a set-user-ID or set-group-ID program or changed its user or group ID, or if it has called `prctl(PR_SET_DUMPABLE, 0)`.
* A reader with `CAP_SYS_PTRACE` in the user namespace of the process can always read it.
* Any other reader cannot read it.

Security modules can restrict this further. A tool needs at least this access to checkpoint the process, so a tool that can checkpoint a process can also read its declaration.

This is the reason a memfd name is used and not an environment variable. The kernel only exposes the environment block that was passed to `execve()`, in `/proc/<pid>/environ`. A variable that a process sets at run time with `setenv()` only exists in the memory of its C library, where a tool cannot find it reliably: statically linked programs have no symbol to look up, and some language runtimes keep their own copy of the environment. An environment variable would therefore have to be set by whatever starts the application, and not by the application that implements the signal handlers. A memfd name can be set by the process itself at any time, from any language that can make a system call, without privileges, and any tool that is allowed to inspect the process can read it without reading its memory.

### Owner of the Memfd

A file descriptor can be passed to another process over an `AF_UNIX` socket, so a process can hold a memfd that a different user created. The tool usually runs with more privileges than that user. Without a check, the user could make the tool send a signal that the user is not allowed to send.

The tool MUST therefore ignore a memfd unless its owner, as reported by `fstat()`, is allowed to send a signal to the process: the owner user ID MUST be equal to the real user ID or the saved set-user-ID of the process, or be the superuser. The tool SHOULD log a warning when it ignores a memfd for this reason.

### Inheritance

A file descriptor is inherited by child processes. The process SHOULD create the memfd with `MFD_CLOEXEC`, so that a program started with `execve()` does not inherit the declaration.

A child that is created with `fork()` and does not call `execve()` inherits the memfd and the signal handlers, so it participates (see "Participation"). An application that forks worker processes that are not meant to participate MUST close the file descriptor or reset the signal disposition in the child.

A child that calls `execve()` shortly after `fork()` participates until the `execve()`. A signal that is pending during `execve()` stays pending for the new program, whose signal dispositions are reset to the default, and the default action of most signals terminates the program. `MFD_CLOEXEC` does not prevent this. The tool MUST therefore make sure that no thread of the process can call `execve()` between the evaluation of the participation rules and the delivery of the signal. On Linux a tool can stop all threads of the process with `ptrace()`, evaluate the rules, send the signal and resume the threads; the kernel then delivers the signal before the process executes another system call.

This only works if the signal can be delivered. `posix_spawn()` creates the child with all signals blocked, and the child still has the memfd and the handlers of its parent until it resets them and calls `execve()`. A signal sent in that window would stay pending and terminate the new program. The tool MUST therefore not send a signal to a process while all of its threads block the signal (see "Checkpoint" and "Restore" for what it does then).

A parent and the children that inherited its memfd share one file, and therefore one readiness report (see "Reporting Readiness"). A child that participates and reports readiness on its own MUST close the inherited file descriptor and create its own memfd.

### Signal Names

A signal name is the name of the signal as defined in `<signal.h>`, including the `SIG` prefix, in upper case, for example `SIGUSR2`. Signal numbers MUST NOT be used, because they differ between architectures.

The following names are valid: `SIGHUP`, `SIGINT`, `SIGQUIT`, `SIGUSR1`, `SIGUSR2`, `SIGPIPE`, `SIGALRM`, `SIGTERM`, `SIGURG`, `SIGXCPU`, `SIGXFSZ`, `SIGVTALRM`, `SIGPROF`, `SIGWINCH`, `SIGIO`, `SIGPWR`.

Real-time signals are not valid in this version. `SIGRTMIN` is defined by the C library and not by the kernel, and C libraries use different values, so the tool cannot know which signal number the application means by `SIGRTMIN+n`.

`SIGKILL` and `SIGSTOP` cannot be caught, so they are not valid. `SIGCONT` resumes a stopped process even when a handler is installed, so it is not valid. The job control stop signals and the signals that report synchronous faults are not valid either.

The tool MUST ignore a key with an invalid value and SHOULD log a warning. It MUST NOT fail the checkpoint or the restore because of it.

## Participation

A process participates in the checkpoint notification if all of the following are true at the time the tool sends the signal:

1. Its declaration contains `CHECKPOINT_SIGNAL` with a valid signal name, in a memfd that passes the check of the section "Owner of the Memfd".
2. It has a signal handler installed for that signal. A signal that is ignored or has the default disposition does not count.
3. It is not stopped and is not a zombie.

The same rules apply to the restore notification with `RESTORE_SIGNAL`, except that the third rule only excludes zombies.

The second rule protects processes that hold the declaration without implementing it, for example a child that inherited the file descriptor. The default action of most signals terminates the process, so the tool MUST NOT signal a process without a handler. A process that receives its signals with `sigwait()` or a `signalfd` has no handler and does not participate.

The tool MUST evaluate every process that is part of the checkpoint or restore individually. Every participating process gets its own signal and its own wait time.

The tool MUST NOT send the checkpoint signal to a process that requests a checkpoint of itself and waits for the result.

## Checkpoint

The tool MUST perform the following steps, in this order, before it freezes any process. The steps apply to the final checkpoint only; a tool that takes incremental memory pre-copies before the final checkpoint MUST NOT perform them for the pre-copies. A tool that is asked to checkpoint processes that are already frozen, for example by a cgroup freezer, MUST NOT perform them either, because the processes cannot run their handlers.

1. The tool records the size of the memfd of every participating process (see "Reporting Readiness").
2. The tool sends the signal named by `CHECKPOINT_SIGNAL` to every participating process. The signal is sent to the process, not to a specific thread.
3. The tool waits for every participating process until one of the following happens, whichever is first:
   * The process has reported readiness.
   * The number of seconds given by `CHECKPOINT_WAIT` has passed since the tool started step 2. The wait time of every process starts at the same moment, so the longest declared wait time bounds the delay of the checkpoint.
   * The process has exited.
4. The tool checkpoints the processes.

The tool MAY enforce an upper limit on `CHECKPOINT_WAIT` and on `RESTORE_WAIT` and SHOULD document it. It SHOULD offer its user a way to disable the protocol.

A process that receives the checkpoint signal SHOULD bring itself into the state in which it wants to be checkpointed, for example by erasing key material or freeing memory. All processes continue to run during the wait. A process MUST expect the checkpoint at any time after the signal and MUST be in an acceptable state when its wait time ends.

If all threads of a participating process block the checkpoint signal, the tool MUST NOT send it (see "Inheritance"). The tool SHOULD send it as soon as a thread no longer blocks it, until the wait time of the process ends. The wait time is not extended for a process that is signalled late. A process that blocks the signal for the whole wait time gets no checkpoint signal, and the tool SHOULD log a warning. A process that keeps the signal blocked and only unblocks it while it waits for events, for example with `ppoll()` or `sigsuspend()`, is signalled when it next waits.

If the process has not handled the checkpoint signal when it is frozen, the signal is still pending. The tool SHOULD NOT record this pending signal in the checkpoint. Otherwise the restored process would prepare for a checkpoint that does not happen.

`CHECKPOINT_WAIT=0` is valid. The tool then sends the signal and does not wait, which is only useful together with a handler that does all its work before the process can be frozen, and this specification gives no such guarantee. Applications SHOULD use a wait time that covers their preparation, or report readiness.

After the checkpoint the processes either cease to exist, or they continue to run because the tool was asked to leave them running or because the checkpoint failed. In the second case the process receives no further signal. A process that continues to run after it has prepared for a checkpoint MUST be able to return to normal operation on its own, for example by generating a new key when it next needs one.

### Reporting Readiness

A participating process MAY report that it is ready before its wait time ends by changing the size of its memfd. The simplest way is to write one byte to it:

```c
write(memfd, "1", 1);
```

`write()` is async-signal-safe, so the process can report readiness from the signal handler.

The tool reads the size of the memfd through `/proc/<pid>/fd/`. It MUST consider the process ready when the size differs from the size that it recorded before it sent the signal. Processes that share one memfd are all considered ready by the same change, so the tool MUST record the size before it sends the signal to the first of them.

A process MUST NOT change the size of the memfd between the receipt of the checkpoint signal and the moment it is ready. At any other time it MAY change the size, for example to truncate the file after many checkpoints. A report that arrives after the wait time has ended has no effect.

The process continues to run after it has reported readiness, until the tool freezes it. It MUST stay in the prepared state during that time.

This mechanism was chosen for the following reasons:

* It needs no privileges and no address of the tool. A process generally cannot send a signal to the tool: the tool usually runs with different credentials, and it is usually outside the PID namespace of the process.
* It does not change the state of the process. A process that stops itself with `SIGSTOP` would also be visible to the tool, but this is not used for three reasons. The kernel ignores a `SIGSTOP` that the first process of a PID namespace sends to itself, so the main process of a container could not report readiness. The parent of the process is notified of a stop and can react to it: `su` and `sudo` stop themselves, and a shell with job control reports the job as stopped. A process that stops itself after its wait time has ended stays stopped.
* The tool does not write to the memfd, so it needs no more access than for reading the declaration.

## Restore

After the tool has re-created the processes, it MUST send the signal named by `RESTORE_SIGNAL` to every participating process. The memfd and the signal handlers are part of the checkpointed state, so the tool MUST restore the memfd with its name, its size and its owner. Participation is evaluated on the restored processes and does not depend on the tool that took the checkpoint.

If `RESTORE_WAIT` is absent or `0`, the tool SHOULD send the signal before the process resumes execution. The thread that receives the signal then runs the handler before it executes any other code of the application. If the tool cannot do this, it MUST send the signal immediately after resuming the process.

This guarantee is limited to one thread. The other threads of the process, and other processes that share memory with it, can run before the handler has finished. An application that must not use a secret after a restore has to take care of this itself, for example by erasing the secret before the checkpoint.

A process can be checkpointed while one of its threads is blocked in a system call such as `read()`, `accept()` or `pause()`. After the restore the system call is executed again. If the restore signal was sent before the process resumed, the handler runs first and the system call does not fail with `EINTR`. A handler that only sets a flag for a main loop that is blocked in such a system call therefore has no effect until the system call returns for another reason. The handler SHOULD do its work itself or wake up the main loop, for example by writing to a pipe or an `eventfd` that the main loop waits on.

If `RESTORE_WAIT` is greater than `0`, the tool MUST send the signal that number of seconds after the process has resumed execution. The process runs with its pre-checkpoint state during that time. This is intended for applications that need to finish some work, such as re-establishing a network connection, before the handler can do its job. Applications that use the restore signal to replace secrets SHOULD NOT declare `RESTORE_WAIT`. The tool MUST evaluate participation when it sends the signal, so a process that has closed its memfd or removed its handler during the wait gets no signal.

The tool MUST send the restore signal once per restore. If a checkpoint is restored several times, each copy receives it.

If all threads of the process block the restore signal at the time it is due, the tool MUST NOT send it at once (see "Inheritance"). It SHOULD send the signal as soon as a thread no longer blocks it. If the signal is still blocked after a grace period, which SHOULD be at least one second, the tool MUST send it anyway, and it stays pending until the process unblocks it. A process that was checkpointed while it blocked the signal therefore runs other code before the handler.

The tool does not wait for the handler to complete and there is no readiness report on restore.

## Future Extensions

Later versions of this specification can add the mechanisms outlined in this section. They are not part of this version. All of them are declared through additional keys in the same memfd name, and a tool that only implements this version ignores those keys.

### Other Readiness Reports

The change of the size of the memfd tells the tool that the process is ready and nothing else. A later version can define reports that carry more information. Possible mechanisms are:

* The content of the memfd. The tool can open the memfd of the process through `/proc/<pid>/fd/` and read it, so the process could write its status into the file, for example that it failed to prepare. Such a definition has to say when the status is reset, because the content of the memfd is part of the checkpoint and is restored with the process.
* The reply to a method call of a transport with a return channel (see "Other Notification Transports").

The following rules apply so that processes and tools of different versions work together:

* A process declares the readiness report that it uses with a key. Without such a key the process uses the size of the memfd or does not report readiness.
* A tool that does not implement the declared readiness report waits for the time given by `CHECKPOINT_WAIT`. A process MUST therefore declare a `CHECKPOINT_WAIT` that is sufficient without a readiness report.
* A tool MUST continue to treat a change of the size of the memfd as a readiness report, as defined in this version.

### Other Notification Transports

This version defines signals as the only way to notify a process. Signals need no connection and can be queued before a restored process resumes execution, but they carry no data: the tool cannot tell the process whether a checkpoint succeeded.

A later version can define additional transports, in particular one based on [UAPI.20 Varlink IPC](varlink.md), in which the process offers a Varlink service on an `AF_UNIX` socket and the tool calls methods on it before the checkpoint and after the restore. A method reply could then serve as the readiness report, and the calls could carry parameters and results. The address of the socket would be declared with a key.

The following rules apply:

* A process MAY declare several transports at the same time. A process that declares a transport from a later version SHOULD also declare `CHECKPOINT_SIGNAL` or `RESTORE_SIGNAL` if it wants to be notified by tools that only implement this version.
* A tool that implements several transports MUST use exactly one of them per process and per operation. It SHOULD prefer the transport that a later version of this specification defines as preferred, and MUST NOT notify the process a second time through another transport.

No key names are reserved for these extensions yet.

## Example

A service installs handlers for `SIGUSR2` and `SIGUSR1` that each set a flag, and then declares them:

```c
cr_fd = memfd_create("checkpoint-restore:CHECKPOINT_SIGNAL=SIGUSR2,CHECKPOINT_WAIT=20,RESTORE_SIGNAL=SIGUSR1", MFD_CLOEXEC);
```

Its main loop does the following:

```c
if (checkpoint_requested) {
	checkpoint_requested = 0;
	explicit_bzero(session_key, sizeof(session_key));
	drop_caches();
	write(cr_fd, "1", 1);		/* ready */
}
if (restore_notified) {
	restore_notified = 0;
	reseed_rng();
}
if (have_request() && !have_session_key())
	generate_session_key(session_key);
```

The tool sends `SIGUSR2`, sees the size of the memfd change after a few milliseconds instead of waiting 20 seconds, and takes the checkpoint. The image does not contain the key. On restore the tool sends `SIGUSR1`. The service generates a new key when it handles the next request, both after a restore and when it was left running after the checkpoint, so a restored copy never uses a key that another copy also has.

The main loop of this service must not block for an unbounded time in a system call, because the handlers only set flags (see "Restore").

## Security Considerations

### Who Can Use the Interface

The interface is designed so that it gives no party an ability that it does not already have.

* Reading the declaration requires the access described in "Reading the Declaration". Another unprivileged user cannot find out which signals a process has declared.
* Knowing the signal does not allow sending it. The kernel only delivers a signal from a sender whose real or effective user ID equals the real or saved user ID of the target, or who has `CAP_KILL` in the user namespace of the target. Security modules can restrict this further. This specification does not change that.
* A party that is allowed to send the checkpoint signal is also allowed to send `SIGSTOP` or `SIGKILL` to the same process. Making a process prepare for a checkpoint is therefore not more than that party can do without this interface.
* The tool only sends a signal that the process has a handler for, so a declaration cannot make a privileged tool terminate a process by naming a signal with a fatal default action.
* A declaration only has an effect if the owner of the memfd is allowed to signal the process (see "Owner of the Memfd"). A user who passes a memfd to a process of another user therefore cannot make the tool send a signal to that process or delay its checkpoint.
* Reporting readiness requires write access to the memfd, which only processes that hold the file descriptor have.

### Signals That Do Not Come From a Tool

A process cannot tell whether a tool sent the checkpoint signal. If any other permitted sender sends it, by mistake or on purpose, the process prepares for a checkpoint that does not happen. This is the same situation as a checkpoint after which the process is left running, and the process has to return to normal operation in the same way.

An application SHOULD therefore declare signals that it does not use for anything else, that administrators do not send by convention and that the kernel does not generate for the process. `SIGHUP`, `SIGINT`, `SIGTERM`, `SIGPIPE` and `SIGALRM` are poor choices. The same applies to the restore signal: an application MUST tolerate running its restore handler without a preceding restore, for example by generating new keys once more than necessary.

### Limits of the Guarantees

A process can delay its own checkpoint by up to `CHECKPOINT_WAIT` seconds. Where the party that requests the checkpoint does not trust the process, the tool's upper limit or its switch to disable the protocol bounds the delay.

The checkpoint signal is advisory. A process that erases secrets in its handler gets no guarantee from this specification that the tool honours the protocol; a tool that does not implement it, or whose user disabled it, checkpoints the process without notice.
