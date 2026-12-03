# Agent notes for `regulad/scoop-regulad`

This is the `regulad` scoop bucket.

## What belongs here

- The bucket adds packages that scoop's own buckets, such as main and extras,
  don't carry. A package they carry stays theirs.
- A package here is either our own software, or another project's software as
  that project releases it. Our own patched forks don't belong here.
- Our own software includes what we add to another project that it doesn't
  have, such as `retry`'s Windows port, the `windows/` directory of
  `regulad/retry`.
- Most packages here should be contributed to the buckets of scoop's own
  `ScoopInstaller` organization, such as `ScoopInstaller/Main` and
  `ScoopInstaller/Extras`, and removed from here once they are accepted there.
- A package we build from another project's untouched source, as
  `regulad/nssm` builds `nssm`, is the exception to the first rule and the
  last. It is interchangeable with the project's own, so it may be here while
  scoop's own buckets carry the same software, and it needn't be removed once
  they do.
