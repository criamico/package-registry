# Deprecated Multiversion Package

This package is used as test data to verify that deprecation information from the
latest version of a package is propagated to all other versions in the registry response.

Version 2.0.0 introduces the `deprecated` field. When querying
`/search?package=deprecated_multiversion&all=true`, both version 1.0.0 and 2.0.0 should
return a `deprecated` field populated with the info from this version.
