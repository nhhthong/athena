# History

When the artifact changes an existing system, find out why that system is the way it is before you judge the change. A design that looks wrong often encodes a lesson someone paid for.

1. List the parts of the existing system that the artifact changes or removes.
2. For each part, follow `../references/why.md`: read the commits and pull requests that introduced it and each later change, and the issues, design notes, and incident reports they link to.
3. For each part, write the reason it exists, quoted from its authors with a link, or "no recorded reason".
4. Check whether the artifact still meets each recorded reason. A reason the artifact breaks without saying so is a finding. Name the commit or document that records it.

Stop when every changed part has a recorded reason or a "no recorded reason" mark.

## Return

A table with each changed part, its recorded reason and link, and whether the artifact keeps, replaces, or breaks it. The findings, each with its source.
