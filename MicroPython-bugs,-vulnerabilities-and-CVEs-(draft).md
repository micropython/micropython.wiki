A security vulnerability is a flaw that someone could use to access data, change something without permission, or disrupt a device or service. A CVE is a public identifier for a vulnerability, such as `CVE-2025-59438`. It gives developers and security tools a common way to find and discuss the issue.

This guide explains what CVEs are, how security vulnerabilities differ from other bugs, and what to include when reporting a possible vulnerability in MicroPython.

The examples are illustrations, not decisions on particular reports. See the [MicroPython security policy](https://docs.micropython.org/en/latest/develop/security.html) for the project's scope and reporting process.

## What a CVE tells you

CVE stands for Common Vulnerabilities and Exposures. A CVE record describes a vulnerability and may identify the affected product and versions, with links to an advisory or fix. Maintainers, product developers and security tools can use the identifier to refer to the same issue. See the [CVE Program's description of the process](https://www.cve.org/About/Process).

A CVE is not a patch, proof that every installation is exploitable, or a complete assessment of a product. A record may be reserved before details are public, and information about affected versions or impact can change as investigation continues. A missing CVE doesn't mean a bug is harmless. Fixes and advisories can exist without a CVE.

A CVE Numbering Authority (CNA) assigns IDs within its scope. Maintainers assess reports and may request an ID from an appropriate CNA; the CNA decides whether and how to assign one under its rules. GitHub is one CNA and provides a request workflow for eligible repository advisories, but submitting a request doesn't automatically assign a CVE. See [GitHub's guidance on requesting a CVE](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/fix-reported-vulnerabilities/publishing-a-repository-security-advisory) and the [CVE Program's reporting guidance](https://www.cve.org/ReportRequest/ReportRequestForNonCNAs).

## Bugs, vulnerabilities and hardening

A **bug** is behaviour that is wrong or differs from the intended behaviour. For example, a parser that rejects a valid input has a bug. A parser that rejects malformed input with an expected exception may be working correctly, although the application still needs to handle the exception.

A **vulnerability** is a weakness that can let someone access data, change behaviour or disrupt a service without permission. For example, a network peer may be able to make a device reveal a password or stop responding. The input path and the attacker's access matter as much as the faulty line of code.

A **security-relevant bug** is a useful description while the consequence is being assessed. It can include a suspected vulnerability, an unsafe default or a defect that makes secure use difficult. The label alone doesn't settle whether a CVE is appropriate.

**Hardening** reduces the chance or impact of a future failure, even when no specific exploitable weakness has been established. Adding a bounds check as defence in depth can be hardening; adding the same check to fix a reachable out-of-bounds write can fix a vulnerability. The change alone doesn't establish which case applies. Investigate the old behaviour and how it could be reached.

## Find the boundary

A security boundary separates something an attacker can control from something they should not be able to access or change. For a suspected issue, describe:

- What the attacker can supply or control, such as a network message, file contents, a peripheral response or Python source.
- Which interface accepts it and what access is needed to reach that interface, including authentication or physical connection where relevant.
- What trusted code does with that input, and which operation reaches the suspected bug.
- What the attacker may gain or disrupt beyond the access they already have.

These are questions for investigation, not conditions that a report must prove before it is sent. An input being theoretically possible doesn't establish that an attacker can deliver it to a particular product. A device may have a network parser but expose it only to an authenticated peer, for example. Conversely, a wired interface isn't automatically trusted: assess who can connect or influence the device at the other end.

MicroPython doesn't promise to sandbox arbitrary Python code. If an attacker can already execute Python of their choice in an interpreter, a memory fault triggered by that code generally doesn't cross an additional security boundary in that interpreter. It is still a bug and should be reported. Assess any separate boundary on its own evidence, such as a host process or another protected component that the attacker was not meant to control. Features such as direct memory access, native code and hardware access make assumptions about isolation particularly unsafe.

Untrusted **data** is different from untrusted **code**. A product may intentionally let a remote client send JSON to a trusted application without allowing that client to run Python. If the application passes that data to a MicroPython function and the function corrupts memory, the data can cross a meaningful boundary. The security assessment depends on the actual path and consequences, not just on the fact that Python called the function.

Normal use of an external interface, such as receiving a packet or connecting a USB host, is also different from invasive physical access, such as attaching a debug probe, reflashing the board or fault injection. The product's design determines which interfaces and physical attacks are relevant. Don't assume physical access or remote access without describing how it is obtained.

## Examples of impact

Security impact is often described in terms of **confidentiality**, **integrity** and **availability**:

- Confidentiality: data is exposed to someone who shouldn't receive it, such as an out-of-bounds read that returns secret bytes to a network client.
- Integrity: data or behaviour is changed without authorisation, such as a write outside a buffer that changes application state, or an authentication check that accepts an unauthorised user.
- Availability: a device or service becomes unavailable, such as a malformed message that repeatedly crashes a network-facing service.

These are possible consequences, not automatic outcomes. An out-of-bounds read may never expose its contents to an attacker. A crash or a write outside a buffer doesn't on its own prove that arbitrary code execution is possible. Record the observed effect separately from a plausible but unverified consequence.

Consider these hypothetical cases:

- A trusted application passes a network client's JSON document to `json.loads`. If malformed bytes cause an out-of-bounds write in the parser, a client who can reach that path may be able to corrupt interpreter memory. The report should establish the input path and investigate the impact. An expected parsing exception handled by the application is different.
- An application passes a filename received over a connection to a file-serving module that is meant to restrict access to one directory. If `../` escapes that directory, the result may be disclosure or modification of other files. Establish the promised restriction and who can supply the filename.
- A TLS client accepts an invalid certificate when its configuration and documented behaviour require verification. A network attacker may be able to impersonate the server. No memory corruption is needed for this to be security-relevant.
- A small request causes a service to hang or reset. That may affect availability if an attacker can reach it and keep the service down. Consider recovery, frequency, required access and the device's actual role. Resource exhaustion, a handled `MemoryError`, or an exception alone doesn't establish a denial-of-service vulnerability.
- A person with an unrestricted REPL triggers an interpreter crash using Python they wrote. That is worth fixing, but the crash alone doesn't show that they crossed a security boundary. If the same defect is reachable through data accepted by a trusted application, assess that path separately.

## Compiler and `.mpy` files

`mpy-cross` runs on a host and compiles Python source into a precompiled `.mpy` file. A service or build system might compile source supplied by another person without intending to run that source on the host. In that setting, a compiler defect triggered by the source could affect the host and cross a different boundary from running Python on a device. Describe how the source reaches `mpy-cross`, the host's privileges and what the compiler actually does. Compilation alone doesn't prove host code execution.

An `.mpy` file is executable code, not a safe data format for an untrusted sender. It can contain bytecode or native machine code. MicroPython checks compatibility information when loading it, but those checks don't establish that its contents are safe or provide a sandbox. Protect the source and integrity of `.mpy` files as you would other code deployed to the device. See the [`.mpy` file documentation](https://docs.micropython.org/en/latest/reference/mpyfiles.html) and [native machine code in `.mpy` files](https://docs.micropython.org/en/latest/develop/natmod.html).

## Reporting and evidence

Report a suspected security issue even if you don't know whether it needs a CVE. Include what you observed and what remains uncertain. If disclosure could put users at risk, use a private route first. Check the project's [security page](https://github.com/micropython/micropython/security) for current reporting options, or contact the project through the details on [micropython.org](https://micropython.org/). If private reporting isn't available, avoid posting exploit details publicly while arranging a confidential route with the maintainers.

A useful report includes:

- The MicroPython version or commit, port and board or host, relevant build options, and whether the firmware is official or modified.
- The input and steps that reach the issue, where it comes from, and the access an attacker would need. State assumptions about who can control it.
- The observed result, including errors, crash details or a sanitizer trace, and the compiler and build options for an instrumented build.
- The suspected security consequence, what supports it and what hasn't been verified. Include any known workaround or fix.
- Affected and unaffected versions or configurations you have actually checked, and the fix commit if known. Don't infer the full affected range from a single test.

Where safe and practical, reproduce the issue on a representative affected build and provide a minimal example. An instrumented host build can expose invalid memory access that doesn't visibly fail on a device; identify the build and don't assume the result applies to every port. Source analysis is welcome when running a test isn't practical. A working exploit isn't required, and tests should be non-destructive and limited to systems you own or are authorised to test. A failed reproduction establishes what happened under those test conditions, not that the issue is impossible. Investigate plausible risks that remain unverified.

Maintainers can help assess the report, identify affected code and coordinate a fix. The relevant CNA makes an assignment decision if a CVE is requested. For a private report, agree on a disclosure approach with the maintainers; don't assume a fix, public advisory and CVE will appear at the same time. Follow the current project reporting guidance for any applicable timelines.

## What product developers should check

A MicroPython advisory describes an issue in a component; your product assessment needs the actual firmware and deployment. Identify the MicroPython revision, port, board configuration, enabled modules and bundled libraries, including vendor SDK versions and local patches. Check whether the affected code is included, whether an attacker can reach it, and what privileges or physical access they need. A fixed release number alone may not describe a vendor fork or backport, so check the relevant fix as well.

Track issues in dependencies alongside MicroPython releases. A bundled library or SDK may already have a CVE, while the impact and available fix can differ by MicroPython port and product configuration. An existing dependency CVE can be the useful tracking reference; whether a separate identifier is appropriate depends on the distinct issue and the CNA's assessment.

Use the advisory, fix and release information to plan an update or a suitable mitigation. For deployed devices, also consider whether the update can be delivered securely, whether users need to change configuration, and whether recovery is possible if the device becomes unavailable.